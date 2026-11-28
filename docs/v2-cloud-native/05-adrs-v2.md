# 05 — Registros de Decisiones Arquitectónicas (ADRs v2 Cloud-Native)

> Estos ADRs documentan las decisiones arquitectónicas de **OrionTicket v2 en AWS**. En v2 sustituyen las decisiones *self-hosted/VPS* de v1 ([ADR-014](../phases/phase-3/adrs/ADR-014-message-broker.md) a [ADR-020](../phases/phase-3/adrs/ADR-020-observability-grafana-cloud.md)) manteniendo intactos los principios de dominio y cero sobreventa.

---

## ADR-V2-001: Migración a Arquitectura Cloud-Native en AWS con ECS Fargate
- **Estado:** Aceptado (Reemplaza ADR-016 y ADR-017 para v2)
- **Contexto:** Se requiere absorber picos masivos de *flash sales* con autoescalamiento horizontal sin administrar servidores ni clusters Kubernetes, a la vez que se cubre un laboratorio integral SAA-C03.
- **Decisión:** Desplegar los microservicios en **Amazon ECS Fargate** dentro de subredes privadas detrás de un **Internal ALB**, conectado a **API Gateway (HTTP API)** mediante **VPC Link**.
- **Justificación:** Elimina la gestión de instancias EC2 y del plano de control de EKS (ahorro de \$72/mes del control plane), ofrece aislamiento por tarea, IAM Task Roles granulares y escalamiento rápido bajo demanda.
- **Consecuencias:** Menor carga operativa; requiere diseñar imágenes livianas y conexiones persistentes (HikariCP + Redis pooling) para tiempos de arranque óptimos.

---

## ADR-V2-002: Identidad CIAM con Amazon Cognito y JWT RS256 en API Gateway
- **Estado:** Aceptado (Evoluciona ADR-015 y ADR-018)
- **Contexto:** Mantener un servicio custom de identidad aumenta el riesgo de seguridad y el mantenimiento operativo. ADR-018 ya proyectaba migrar a un IdP dedicado post-MVP.
- **Decisión:** Adoptar **Amazon Cognito User Pools** emitiendo JWT firmados con **RS256**, validados de forma nativa en **API Gateway (HTTP API JWT Authorizer)** antes de alcanzar la VPC privada.
- **Justificación:** Descarga la autenticación, MFA, políticas de contraseñas y rotación JWKS a un servicio administrado; evita tráfico no autenticado hacia ECS Fargate.
- **Consecuencias:** El `tenant_id` se propaga como claim personalizado (`custom:tenant_id`) y los microservicios siguen validando autorización y aislamiento multi-tenant en su capa de aplicación.

---

## ADR-V2-003: Motor de Concurrencia en Memoria con ElastiCache for Redis
- **Estado:** Aceptado (Nuevo en v2)
- **Contexto:** Durante un *flash sale*, miles de usuarios compiten simultáneamente por los mismos asientos o zonas de admisión general. Resolver todos los bloqueos temporales directamente sobre filas de PostgreSQL genera contención de locks y degradación severa.
- **Decisión:** Utilizar **Amazon ElastiCache for Redis** en subred aislada de datos para:
  1. **Asientos físicos:** bloqueos atómicos con `SET NX EX 600` (o script Lua atómico multi-asiento).
  2. **Tickets sueltos (Admisión General):** scripts Lua atómicos que validan disponibilidad y actualizan contadores (`reserved`) en milisegundos.
- **Justificación:** Operaciones O(1) en memoria con latencia sub-milisegundo y expiración automática TTL de 10 minutos sin saturar RDS.
- **Consecuencias:** RDS PostgreSQL sigue siendo la fuente de la verdad ACID para ventas confirmadas; si Redis se reinicia, el estado se reconstruye desde RDS.

---

## ADR-V2-004: Sala de Espera Virtual en Amazon DynamoDB con TTL
- **Estado:** Aceptado (Nuevo en v2)
- **Contexto:** Ante avalanchas de tráfico (decenas de miles de usuarios simultáneos al abrir ventas), incluso el motor de reservas necesita un amortiguador de admisión ordenada.
- **Decisión:** Implementar una **Sala de Espera Virtual** respaldada por **Amazon DynamoDB (On-Demand)** con atributo **TTL** habilitado.
- **Justificación:** DynamoDB escala horizontalmente de forma casi instantánea sin pre-calentamiento, ofrece latencias de un dígito de milisegundo y elimina sesiones expiradas automáticamente vía TTL sin costo de escritura.
- **Consecuencias:** Se introduce el header `X-Queue-Token` obligatorio para eventos con `waiting_room_enabled = true`.

---

## ADR-V2-005: Persistencia Transaccional Core en RDS PostgreSQL Multi-AZ
- **Estado:** Aceptado (Evoluciona ADR-008)
- **Contexto:** Las transacciones financieras, órdenes confirmadas, inventario definitivo y auditoría exigen cumplimiento estricto ACID y alta disponibilidad ante fallos de zona.
- **Decisión:** Utilizar **Amazon RDS PostgreSQL 16 en despliegue Multi-AZ** dentro de subredes aisladas de datos, con cifrado KMS, `rds.force_ssl = 1` y constraints `UNIQUE`/`CHECK` que refuerzan cero sobreventa.
- **Justificación:** Replicación síncrona a una instancia Standby en otra AZ con failover automático (RPO = 0, RTO ≤ 2 min) y backups automatizados con Point-in-Time Recovery (PITR).
- **Consecuencias:** Mayor costo por hora en ejecución continua; se mitiga en laboratorio con la estrategia de encendido/apagado bajo demanda en Terraform.

---

## ADR-V2-006: Desacoplamiento de Órdenes/Pagos con SQS (DLQ) y Emisión Serverless con EventBridge + Lambda + S3
- **Estado:** Aceptado (Reemplaza ADR-014 y ADR-019 para v2)
- **Contexto:** Procesar pagos y generar códigos QR de forma síncrona acopla el checkout a latencias externas y procesamiento intensivo de imágenes/PDF.
- **Decisión:**
  1. **Amazon SQS con Dead-Letter Queue (`maxReceiveCount = 3`)** para amortiguar picos de procesamiento de órdenes y pagos.
  2. **Amazon EventBridge + AWS Lambda + S3 privado** para emitir boletos QR de manera asíncrona al confirmarse el pago (`OrderPaid`), entregando acceso al comprador mediante **S3 Presigned URLs** temporales (300s).
- **Justificación:** Elimina la administración de RabbitMQ, escala a cero cuando no hay ventas, garantiza entrega confiable y nunca expone los boletos en buckets públicos.
- **Consecuencias:** Requiere consumidores estrictamente idempotentes (`Idempotency-Key` y clave única en `tickets`) y monitoreo activo de la DLQ en CloudWatch.

---

## ADR-V2-007: Distribución Global del Frontend y Mapas con Route 53 + CloudFront + S3 (OAC)
- **Estado:** Aceptado (Nuevo en v2)
- **Contexto:** Durante picos de tráfico, el 80%+ de las solicitudes son lecturas de la SPA y mapas de asientos estáticos.
- **Decisión:** Alojar el frontend estático (SPA) y los mapas de asientos en un **bucket S3 privado** expuesto exclusivamente a través de **Amazon CloudFront** con **Origin Access Control (OAC)** y DNS en **Route 53**.
- **Justificación:** Absorbe el tráfico estático en ubicaciones de borde globales con latencia `p95 ≤ 100 ms`, reduce carga en el backend y bloquea todo acceso directo a S3.

---

## ADR-V2-008: Infraestructura como Código con Terraform + GitHub Actions (OIDC) y Estrategia On-Demand
- **Estado:** Aceptado (Nuevo en v2)
- **Contexto:** Mantener recursos Multi-AZ (RDS, NAT Gateway, ElastiCache, Fargate) encendidos 24/7 en entorno de laboratorio dispara los costos mensuales. Además, almacenar Access Keys en GitHub Secrets es un riesgo de seguridad.
- **Decisión:** Gestionar el 100% de la infraestructura con **Terraform** (estado remoto en S3 con bloqueo nativo/DynamoDB) ejecutado desde **GitHub Actions autenticado vía OIDC** (`AssumeRoleWithWebIdentity`), con flujos `infra-up` y `infra-down`.
- **Justificación:** Infraestructura inmutable, reproducible, sin credenciales estáticas y con control financiero estricto.

---

## ADR-V2-009: Observabilidad Nativa con Amazon CloudWatch
- **Estado:** Aceptado (Reemplaza ADR-020 para v2)
- **Contexto:** Se requiere observabilidad unificada sin operar infraestructura adicional de agentes/collectors.
- **Decisión:** Centralizar logs estructurados JSON, métricas de negocio/latencia (`p95`, `p99`), métricas de cola SQS/DLQ y alarmas operativas en **Amazon CloudWatch**.
- **Justificación:** Integración nativa con API Gateway, ALB, ECS Fargate, RDS, ElastiCache, DynamoDB, SQS y Lambda sin sobrecarga operativa.
