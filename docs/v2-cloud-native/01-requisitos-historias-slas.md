# 01 — Requisitos, Historias de Usuario y SLAs (OrionTicket v2)

> **Versión:** 2.0 (Cloud-Native AWS)  
> **Estado:** Aprobado para Fase 0  
> **Alineación:** AWS Well-Architected Framework & SAA-C03

---

## 1. Actores del Sistema

| Actor | Descripción | Canal / Grupo Cognito |
|---|---|---|
| **Platform Super Admin** | Administra la plataforma SaaS, da de alta/suspende tenants (organizadores) y supervisa métricas globales. | `ROLE_SUPER_ADMIN` |
| **Organizer Admin** | Opera dentro de su `tenant_id`: crea eventos, configura recintos/zonas/asientos, precios, lotes y consulta reportes de su organización. | `ROLE_ORGANIZER_ADMIN` |
| **Buyer (Comprador)** | Usuario final registrado que navega el catálogo, ingresa a la sala de espera virtual, reserva entradas, paga y descarga sus boletos QR. | `ROLE_BUYER` |
| **Door Validator** | Personal en puerta que valida la autenticidad y estado de los códigos QR del evento de su `tenant_id`. | `ROLE_VALIDATOR` |
| **Sistema / Servicios Asíncronos** | Workers en ECS Fargate, Amazon SQS, EventBridge y AWS Lambda que procesan pagos, expiraciones y generación de QR. | Roles IAM internos |

---

## 2. Requisitos Funcionales (RF)

### 2.1 Multi-Tenancy y Catálogo
- **RF-01 — Gestión de Tenants:** El Super Admin puede crear, suspender y configurar organizadores (tenants) con identificador único `tenant_id` y parámetros de marca blanca (logo, colores, subdominio/slug).
- **RF-02 — Aislamiento de Datos por Tenant:** Toda operación de lectura y escritura sobre eventos, recintos, inventario, órdenes y boletos debe filtrarse y validarse estrictamente por `tenant_id` derivado del token JWT (o del contexto público del evento en catálogo).
- **RF-03 — Gestión de Eventos y Sesiones:** Un Organizer Admin puede crear, editar, publicar y cancelar eventos con múltiples fechas/sesiones, vinculándolos a un recinto y configuración de aforo.
- **RF-04 — Catálogo Público de Eventos:** Cualquier usuario puede consultar eventos publicados, filtrar por categoría/fecha/ciudad/organizador y descargar el mapa de asientos estático servido vía CloudFront + S3.

### 2.2 Inventario Híbrido
- **RF-05 — Inventario de Asientos Físicos (Numerados):** El sistema permite definir zonas, secciones, filas y asientos individuales. Cada asiento sigue la máquina de estados estricta: `AVAILABLE → LOCKED → SOLD` (y retorno `LOCKED → AVAILABLE` por expiración o cancelación).
- **RF-06 — Inventario de Tickets Sueltos (Admisión General):** El sistema permite definir zonas/lotes por capacidad agregada (`total_capacity`, `reserved_count`, `sold_count`) controlados mediante operaciones atómicas que garantizan `reserved_count + sold_count <= total_capacity`.
- **RF-07 — Consulta de Disponibilidad en Tiempo Real:** El comprador visualiza disponibilidad actualizada de asientos y zonas con latencia mínima leyendo desde el estado en memoria (Redis) sincronizado con PostgreSQL.

### 2.3 Sala de Espera Virtual y Concurrencia
- **RF-08 — Sala de Espera Virtual (Flash Sales):** Para eventos marcados con alta demanda, los usuarios ingresan a una cola virtual en DynamoDB, reciben un token de turno (`queue_token`) y avanzan en orden FIFO controlado por tasa de admisión.
- **RF-09 — Expiración Automática de Turno:** Los registros de cola y pases activos en DynamoDB poseen un atributo `ttl` que limpia automáticamente sesiones inactivas o expiradas sin procesos manuales.
- **RF-10 — Reserva Temporal Exclusiva (Hold de 10 Minutos):** Al seleccionar asientos físicos o tickets sueltos, el sistema adquiere un bloqueo exclusivo en ElastiCache for Redis (`SET NX EX 600` para asientos; script Lua atómico para admisión general) y persiste la reserva en estado `HOLD_ACTIVE`.
- **RF-11 — Liberación Automática de Holds:** Si el comprador no completa el pago en 10 minutos, el bloqueo en Redis expira y un proceso/evento libera el inventario y transiciona la reserva a `EXPIRED`.

### 2.4 Checkout, Pagos e Idempotencia
- **RF-12 — Creación de Orden de Compra:** A partir de un `reservation_id` válido y vigente, el comprador crea una orden de compra vinculada a su usuario y `tenant_id`, con cálculo inmutable de subtotal, comisión de servicio y total.
- **RF-13 — Procesamiento de Pago Idempotente:** Toda solicitud de pago y webhook de pasarela requiere `Idempotency-Key`. Reintentos con la misma clave devuelven el resultado previo sin duplicar cargos ni transiciones.
- **RF-14 — Amortiguación de Picos con SQS:** Las confirmaciones de orden/pago se encolan en Amazon SQS (con Dead-Letter Queue tras `maxReceiveCount = 3`) para desacoplar el pico transaccional y garantizar procesamiento confiable.
- **RF-15 — Confirmación Transaccional ACID:** Al confirmarse el pago, una transacción ACID en RDS PostgreSQL marca la orden como `PAID`, los asientos como `SOLD` (o incrementa `sold_count` y decrementa `reserved_count`) y registra el evento en el bus.

### 2.5 Emisión Asíncrona de Boletos y Acceso
- **RF-16 — Emisión Asíncrona de Boletos QR:** Al publicarse el evento `OrderPaid` en Amazon EventBridge, una función AWS Lambda genera el código QR firmado criptográficamente, crea el archivo/artefacto del boleto y lo almacena en un bucket S3 privado cifrado.
- **RF-17 — Entrega Segura vía Presigned URLs:** El comprador consulta sus boletos y obtiene URLs prefirmadas de S3 (validez corta, ej. 5 minutos) para descargar/visualizar su entrada sin exponer el bucket públicamente.
- **RF-18 — Validación en Puerta (First-Scan-Wins):** El validador escanea el QR; el primer escaneo válido marca el boleto como `USED` de forma atómica y rechaza cualquier intento posterior como duplicado (`ALREADY_USED`).

### 2.6 Operación y Costos (Laboratorio + SaaS)
- **RF-19 — Infraestructura Encendido/Apagado Bajo Demanda:** Toda la infraestructura AWS debe poder desplegarse (`terraform apply`) y destruirse (`terraform destroy`) de forma reproducible desde GitHub Actions usando OIDC, preservando estado remoto en S3.

---

## 3. Requisitos No Funcionales (RNF)

| ID | Categoría | Requisito | Mecanismo AWS / Técnico |
|---|---|---|---|
| **RNF-01** | Consistencia / Cero Sobreventa | **0% de sobreventa** bajo picos de concurrencia de al menos 10,000 usuarios simultáneos intentando reservar el mismo bloque de asientos. | ElastiCache Redis (`SET NX EX` + Lua atómico) + transacción ACID y constraints `UNIQUE`/`CHECK` en RDS PostgreSQL. |
| **RNF-02** | Latencia (Reservas) | Tiempo de respuesta `p95 ≤ 150 ms` y `p99 ≤ 300 ms` para operaciones de bloqueo de asientos/tickets. | Redis en memoria en subred privada + HTTP API Gateway + ECS Fargate con conexiones persistentes. |
| **RNF-03** | Latencia (Catálogo / Mapas) | Tiempo de entrega `p95 ≤ 100 ms` para activos estáticos, SPA y mapas de asientos. | Amazon CloudFront + S3 con Origin Access Control (OAC). |
| **RNF-04** | Escalabilidad Horizontal | Autoescalamiento automático de tareas ECS Fargate ante CPU > 65% o longitud de cola SQS elevada. | ECS Service Auto Scaling (Target Tracking) + SQS buffering. |
| **RNF-05** | Alta Disponibilidad | Disponibilidad del núcleo transaccional ≥ **99.9%** con failover automático de base de datos en < 60–120 s. | Despliegue Multi-AZ (2+ AZs), RDS PostgreSQL Multi-AZ, ALB Multi-AZ, ECS distribuido en múltiples AZs. |
| **RNF-06** | Seguridad Perimetral | 100% de los microservicios, RDS y Redis aislados en subredes privadas sin IP pública; tráfico cifrado TLS 1.2/1.3 en tránsito y KMS en reposo. | VPC con subredes públicas/privadas, API Gateway VPC Link, Internal ALB, Security Groups con mínimo privilegio, KMS. |
| **RNF-07** | Identidad y Autenticación | Validación nativa de JWT RS256 en el borde sin consultar la base de datos por petición; cero credenciales estáticas en CI/CD. | Amazon Cognito + HTTP API JWT Authorizer + GitHub Actions OIDC (`AssumeRoleWithWebIdentity`). |
| **RNF-08** | Resiliencia Asíncrona | Cero pérdida de mensajes ante fallos transitorios de consumidores; trazabilidad de fallos permanentes. | SQS con DLQ + EventBridge retry policy + Lambda DLQ + alarmas CloudWatch. |
| **RNF-09** | Observabilidad | Logs estructurados JSON con `correlation_id` y `tenant_id`, métricas personalizadas p95/p99 y alarmas accionables. | Amazon CloudWatch Logs, CloudWatch Metrics (EMF) y CloudWatch Alarms. |
| **RNF-10** | Eficiencia de Costos | Capacidad de reducir costo a ~\$0 USD fuera de horario de laboratorio/pruebas manteniendo código e infraestructura versionada. | Terraform modular con pipelines `up` / `down`, Fargate bajo demanda, DynamoDB On-Demand y S3 Lifecycle rules. |

---

## 4. Historias de Usuario (Backlog por Épicas)

### Épica 1 — Multi-Tenancy, Identidad y Catálogo
- **HU-01 (Registro y Autenticación CIAM):** *Como comprador*, quiero registrarme e iniciar sesión con correo y contraseña mediante Amazon Cognito, *para* recibir un JWT RS256 seguro y operar dentro de la plataforma sin exponer mis credenciales a cada microservicio.
  - **Criterios de aceptación:** Cognito emite `id_token` y `access_token` firmados con RS256; API Gateway rechaza tokens expirados o inválidos con `401 Unauthorized`; los claims incluyen `sub`, `cognito:groups` y `custom:tenant_id` (cuando aplica).
- **HU-02 (Alta de Organizador / Tenant):** *Como Super Admin*, quiero crear un nuevo organizador con su `tenant_id` y configuración white-label, *para* habilitarle un entorno aislado de operación.
  - **Criterios de aceptación:** Solo `ROLE_SUPER_ADMIN` puede invocar el endpoint (`403` para otros roles); el `tenant_id` es inmutable; el organizador no puede consultar recursos de otro tenant.
- **HU-03 (Publicación de Evento con Inventario Híbrido):** *Como Organizer Admin*, quiero crear un evento con zonas numeradas (filas/asientos) y zonas de admisión general (capacidad agregada) y subir el mapa de asientos, *para* publicarlo a la venta.
  - **Criterios de aceptación:** El mapa estático se almacena en S3 y se entrega por CloudFront; se crean registros de inventario consistentes en RDS y se precarga disponibilidad en Redis al abrir ventas.

### Épica 2 — Sala de Espera Virtual y Motor de Concurrencia
- **HU-04 (Ingreso a Sala de Espera Virtual):** *Como comprador en un flash sale*, quiero entrar a una sala de espera virtual y ver mi posición/estado de turno, *para* acceder al checkout de forma justa sin que el sitio caiga.
  - **Criterios de aceptación:** Se crea un registro en DynamoDB con `ttl`; solo los usuarios con estado `ADMITTED` y `X-Queue-Token` vigente pueden invocar el endpoint de reserva de eventos protegidos (`429`/`403` en caso contrario).
- **HU-05 (Bloqueo Atómico de Asientos Físicos):** *Como comprador*, quiero seleccionar uno o más asientos numerados y bloquearlos por 10 minutos, *para* completar mi pago sin que otro usuario los compre simultáneamente.
  - **Criterios de aceptación:** El bloqueo usa `SET NX EX 600` (o Lua multi-key atómico) en Redis; si al menos un asiento ya está `LOCKED` o `SOLD`, la operación falla atómicamente con `409 Conflict` sin bloquear parcialmente otros asientos.
- **HU-06 (Reserva Atómica de Tickets Sueltos):** *Como comprador*, quiero reservar `N` boletos de admisión general por 10 minutos, *para* asegurar mi cupo en zonas sin asiento numerado.
  - **Criterios de aceptación:** Un script Lua en Redis verifica `available >= N` y descuenta atómicamente; si no hay cupo suficiente devuelve `409 Conflict`; la suma de reservas + vendidos nunca supera la capacidad total.
- **HU-07 (Liberación Automática por Expiración):** *Como sistema*, quiero liberar automáticamente las reservas cuyo hold de 10 minutos expire sin pago, *para* devolver el inventario a estado disponible.
  - **Criterios de aceptación:** Al vencer el TTL de 10 min, el asiento vuelve a `AVAILABLE` (o se restituye el contador de admisión general) y la reserva en RDS cambia a `EXPIRED`.

### Épica 3 — Checkout, Pago Idempotente y Emisión Serverless
- **HU-08 (Checkout y Pago Idempotente):** *Como comprador*, quiero confirmar y pagar mi reserva enviando una `Idempotency-Key`, *para* evitar cobros duplicados si reintento por mala conexión.
  - **Criterios de aceptación:** Dos peticiones con la misma `Idempotency-Key` devuelven la misma orden/resultado; el procesamiento de confirmación viaja por SQS; si falla 3 veces pasa a DLQ y dispara alarma en CloudWatch.
- **HU-09 (Generación Asíncrona de QR y Descarga Segura):** *Como comprador*, quiero que tras confirmarse mi pago se genere mi boleto QR y pueda descargarlo mediante un enlace temporal seguro, *para* presentar mi entrada el día del evento.
  - **Criterios de aceptación:** El evento `OrderPaid` en EventBridge dispara Lambda; Lambda genera el QR, lo guarda en S3 privado cifrado (SSE-KMS/SSE-S3) y actualiza el registro del boleto; el API entrega una Presigned URL válida por 5 minutos.
- **HU-10 (Validación en Puerta):** *Como Door Validator*, quiero escanear el código QR de un asistente, *para* confirmar su ingreso único y prevenir fraudes por boletos duplicados.
  - **Criterios de aceptación:** El primer escaneo válido retorna `200 OK` y marca `USED`; un segundo escaneo del mismo boleto retorna `409 Conflict` con código `TICKET_ALREADY_USED`.

### Épica 4 — Infraestructura, Seguridad y Caos (SAA-C03)
- **HU-11 (Despliegue IaC Reproducible sin Credenciales Estáticas):** *Como arquitecto/DevOps*, quiero desplegar y destruir el stack completo con Terraform desde GitHub Actions vía OIDC, *para* mantener inmutabilidad, seguridad y control de costos.
- **HU-12 (Validación de Carga Extrema y Failover):** *Como equipo de ingeniería*, quiero ejecutar pruebas k6 simulando flash sales y provocar un failover de RDS Multi-AZ, *para* demostrar cumplimiento de SLAs y cero sobreventa.

---

## 5. Acuerdos de Nivel de Servicio (SLAs, SLOs y SLIs)

### 5.1 Matriz de SLAs / SLOs

| Dominio / Flujo | SLI (Indicador medido en CloudWatch / k6) | SLO (Objetivo interno) | SLA (Compromiso externo) |
|---|---|---|---|
| **Disponibilidad Plataforma (API Core)** | `% de peticiones 2xx/3xx/4xx válidas sobre total (excl. 5xx)` | **99.95%** mensual | **99.9%** mensual (~43.8 min/mes downtime máx.) |
| **Integridad de Inventario** | `Cantidad de asientos/tickets sobrevendidos` | **0** (estricto) | **0 sobreventas** (cero tolerancia) |
| **Latencia Reserva (Hold en Redis)** | Latencia `POST /v2/reservations` | `p95 ≤ 120 ms` / `p99 ≤ 250 ms` | `p95 ≤ 150 ms` / `p99 ≤ 300 ms` |
| **Latencia Catálogo / Mapas (CloudFront)** | Tiempo al primer byte (TTFB) en borde | `p95 ≤ 80 ms` | `p95 ≤ 100 ms` |
| **Latencia Sala de Espera (DynamoDB)** | Latencia `POST/GET /v2/waiting-room` | `p95 ≤ 100 ms` | `p95 ≤ 150 ms` |
| **Emisión Asíncrona de Boleto QR** | Tiempo desde `OrderPaid` hasta objeto disponible en S3 | `p95 ≤ 5 s` | `p95 ≤ 15 s` |
| **Validación en Puerta (QR Scan)** | Latencia `POST /v2/access/validate` | `p95 ≤ 100 ms` | `p95 ≤ 200 ms` |
| **Tasa de Error Servidor (5xx)** | `% de respuestas HTTP 5xx sobre tráfico total` | `< 0.1%` | `< 0.5%` |

### 5.2 Objetivos de Recuperación ante Desastres (RPO / RTO)

| Componente | Estrategia AWS | RPO (Pérdida máxima de datos) | RTO (Tiempo máximo de recuperación) |
|---|---|---|---|
| **RDS PostgreSQL (Multi-AZ)** | Replicación síncrona a instancia Standby en otra AZ + backups automáticos diarios (retención 7 días) | **0 s** (failover Multi-AZ) / ≤ 5 min (PITR) | **≤ 2 minutos** (failover automático) |
| **ElastiCache for Redis** | Replication Group Multi-AZ con Automatic Failover (en producción) / reconstrucción desde RDS si hay pérdida | **< 1 s** (Multi-AZ) | **≤ 1 minuto** |
| **DynamoDB (Sala de Espera)** | Replicación nativa en 3 AZs + PITR opcional | **0 s** | **Automático (transparente)** |
| **S3 (Boletos QR y Mapas)** | Durabilidad 99.999999999% (11 nueves), replicación multi-AZ nativa y versionado en bucket de artefactos | **0 s** | **Automático** |
| **ECS Fargate (Microservicios)** | Tareas distribuidas en ≥ 2 AZs con health checks ALB | **N/A (stateless)** | **≤ 60 s** (reemplazo automático de tarea) |
