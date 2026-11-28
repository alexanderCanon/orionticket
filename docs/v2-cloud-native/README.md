# OrionTicket v2 — Arquitectura Cloud-Native en AWS

> **Rama:** `docs/v2-cloud-native`  
> **Fase actual:** Fase 0 — Ingeniería y Documentación  
> **Propósito dual:** Plataforma SaaS multi-tenant comercial (marca blanca) de venta de entradas de alta concurrencia + laboratorio práctico integral para **AWS Certified Solutions Architect – Associate (SAA-C03)**.

---

## 1. Visión General

**OrionTicket v2** evoluciona la plataforma hacia una arquitectura **100% cloud-native en AWS**, diseñada para absorber picos masivos de tráfico (*flash sales*) con **cero sobreventa**, aislamiento estricto multi-tenant (`tenant_id`), despliegue declarativo con **Terraform + GitHub Actions (OIDC)** y estrategia operativa de encendido/apagado bajo demanda para optimización de costos.

### Pilares funcionales
- **Multi-Tenant SaaS:** Múltiples organizadores aislados lógicamente por `tenant_id` (eventos, inventario, órdenes, reportes y branding).
- **Inventario Híbrido:**
  - *Asientos Físicos (Numerados):* control individual por fila/asiento con ciclo de vida estricto (`AVAILABLE → LOCKED → SOLD`).
  - *Tickets Sueltos (Admisión General / Zonas):* control agregado mediante contadores atómicos (`total`, `reserved`, `sold`).
- **Alta Demanda sin Sobreventa:**
  - *Sala de Espera Virtual* (DynamoDB + TTL) para admisión controlada por turnos.
  - *Seat/Ticket Hold* exclusivo de **10 minutos** en memoria (ElastiCache for Redis) con expiración automática.
  - *Emisión Asíncrona* con idempotencia de pago y generación desacoplada de boletos QR vía EventBridge + Lambda + S3 Presigned URLs.

---

## 2. Índice de Documentación v2

| # | Documento | Contenido principal |
|---|---|---|
| 01 | [Requisitos, Historias de Usuario y SLAs](01-requisitos-historias-slas.md) | Requisitos Funcionales (RF), No Funcionales (RNF), Épicas e Historias de Usuario, SLAs, SLOs y SLIs |
| 02 | [Modelo de Datos y Diccionario de Datos](02-modelo-datos-y-diccionario.md) | Modelo Entidad-Relación (RDS PostgreSQL Multi-AZ), esquemas NoSQL (DynamoDB, Redis) y Data Dictionary completo |
| 03 | [Contrato de API REST](03-api-contract.md) | Endpoints por dominio, códigos HTTP, headers estándar, autenticación JWT, idempotencia, rate limiting y estructura de errores |
| 04 | [Seguridad, IAM y Topología de Red VPC](04-seguridad-iam-y-vpc.md) | Seguridad perimetral, Amazon Cognito (RS256), matriz IAM (mínimo privilegio + OIDC), cifrado KMS y diseño detallado de VPC |
| 05 | [Registros de Decisiones Arquitectónicas (ADRs v2)](05-adrs-v2.md) | Decisiones técnicas de la migración cloud-native en AWS, trade-offs y alineación con SAA-C03 |
| 06 | [Diagramas de Arquitectura y UML](06-diagramas-arquitectura-y-uml.md) | Casos de uso, secuencia (flujos críticos), actividades, clases de dominio y despliegue completo en AWS |

---

## 3. Hoja de Ruta Metodológica

```mermaid
flowchart LR
    F0["Fase 0\nIngeniería y Docs\n(/docs)"] --> F1["Fase 1\nCimientos Cloud y Red\n(Terraform, VPC, Cognito,\nAPIGW, ALB, Fargate, RDS)"]
    F1 --> F2["Fase 2\nMotor de Concurrencia\n(ElastiCache Redis + SQS\nAsientos y Tickets Sueltos)"]
    F2 --> F3["Fase 3\nEscala Masiva y Eventos\n(DynamoDB Queue, EventBridge,\nLambda QR, S3, CloudFront, R53)"]
    F3 --> F4["Fase 4\nPruebas de Carga y Caos\n(k6 p95/p99, cero sobreventa,\nFailover Multi-AZ, CloudWatch)"]
```

| Fase | Objetivo | Entregables Clave |
|---|---|---|
| **Fase 0** | Ingeniería y Documentación | Requisitos, Historias de Usuario, SLAs, ER + Data Dictionary, Contrato API, Seguridad/IAM/VPC, ADRs, Diagramas UML |
| **Fase 1** | Cimientos Cloud y Red | Terraform con estado remoto en S3 + lock, GitHub Actions OIDC, VPC (públicas/privadas, NAT, VPC Endpoints), Cognito, API Gateway, Internal ALB, ECS Fargate, RDS PostgreSQL Multi-AZ |
| **Fase 2** | Motor de Concurrencia | Integración ElastiCache for Redis (`SET NX EX` y scripts Lua atómicos) + SQS con DLQ para órdenes y pagos |
| **Fase 3** | Escala Masiva y Eventos | Sala de Espera Virtual en DynamoDB (TTL), EventBridge + Lambda de generación QR en S3 privado con Presigned URLs, CloudFront + Route 53 |
| **Fase 4** | Pruebas de Carga y Caos | Pruebas extremas con k6 (latencia p95/p99 y validación de cero sobreventa), prueba de failover RDS Multi-AZ y validación de alarmas CloudWatch |
