# 04 — Seguridad, IAM y Topología de Red VPC (OrionTicket v2)

> **Principios guía:** Defense in Depth, Least Privilege (mínimo privilegio), Zero Static Credentials (OIDC + IAM Task Roles), cifrado extremo a extremo (TLS 1.2/1.3 y AWS KMS) y aislamiento total de cómputo y datos en subredes privadas.

---

## 1. Arquitectura de Seguridad

### 1.1 Identidad y Autenticación (Amazon Cognito — CIAM)
- **User Pool único multi-tenant** con atributos personalizados: `custom:tenant_id` (UUID) y grupos RBAC (`ROLE_SUPER_ADMIN`, `ROLE_ORGANIZER_ADMIN`, `ROLE_BUYER`, `ROLE_VALIDATOR`).
- **Firma asimétrica RS256:** Cognito publica sus claves públicas en `https://cognito-idp.<region>.amazonaws.com/<userPoolId>/.well-known/jwks.json`.
- **Validación en el borde:** Amazon API Gateway (HTTP API) usa un **Cognito JWT Authorizer** nativo que verifica firma, `iss`, `aud` y `exp` antes de reenviar la petición por el VPC Link al Internal ALB.
- **Defensa en profundidad en microservicios:** Cada servicio en ECS Fargate extrae `sub`, `cognito:groups` y `custom:tenant_id` del JWT verificado y aplica validación de pertenencia (`tenant_id`) en la capa de aplicación antes de tocar RDS/Redis/DynamoDB.

### 1.2 Seguridad Perimetral y de Datos
| Capa | Control implementado |
|---|---|
| **DNS y Borde** | Route 53 + CloudFront con HTTPS obligatorio (ACM TLS 1.3), encabezados de seguridad (HSTS, CSP, X-Content-Type-Options) y **Origin Access Control (OAC)** hacia buckets S3 privados (Block Public Access = ON). |
| **API Gateway** | Rate limiting / throttling por ruta, validación JWT nativa, CORS estricto por dominio white-label. |
| **Secretos y Credenciales** | Credenciales de RDS, Redis y llaves de pasarela en **AWS Secrets Manager** con rotación automática; inyección segura a ECS vía `secrets` en Task Definition. |
| **Cifrado en Reposo** | Claves administradas por el cliente (**AWS KMS CMK**) para RDS PostgreSQL, ElastiCache Redis, DynamoDB, SQS, S3 (boletos QR) y CloudWatch Logs. |
| **Cifrado en Tránsito** | TLS 1.3 en CloudFront/API Gateway; TLS en tránsito habilitado en RDS (`rds.force_ssl = 1`) y ElastiCache (`transit_encryption_enabled = true`). |
| **Entrega de Boletos QR** | Bucket S3 completamente privado; acceso del comprador únicamente vía **S3 Presigned URLs** con validez de 300 segundos generadas bajo demanda tras verificar propiedad (`holder_sub == jwt.sub`). |

---

## 2. Matriz IAM (Principio de Mínimo Privilegio)

> **Regla absoluta:** Cero usuarios IAM con Access Keys estáticas. Todos los workloads usan **IAM Roles** temporales vía STS.

| Identidad / Rol IAM | Principal (Trust Policy) | Permisos Permitidos (Scoped por ARN) | Propósito |
|---|---|---|---|
| `orion-ecs-execution-role` | `ecs-tasks.amazonaws.com` | `ecr:GetAuthorizationToken`, `ecr:BatchGetImage`, `logs:CreateLogStream`, `logs:PutLogEvents`, `secretsmanager:GetSecretValue` (solo prefijo `orionticket/*`), `kms:Decrypt` | Arranque de contenedores Fargate e inyección de secretos |
| `orion-ecs-core-task-role` | `ecs-tasks.amazonaws.com` | `dynamodb:GetItem/PutItem/UpdateItem/Query` (solo tabla `orionticket_waiting_room` y sus GSIs), `sqs:SendMessage/ReceiveMessage/DeleteMessage` (solo colas `orion-orders-*`), `events:PutEvents` (solo bus `orion-events`), `s3:GetObject` (solo `orion-tickets-private/*` para generar Presigned URLs) | Permisos en tiempo de ejecución de los microservicios core |
| `orion-lambda-qr-role` | `lambda.amazonaws.com` | `s3:PutObject` (solo `arn:aws:s3:::orion-tickets-private/tenants/*`), `kms:GenerateDataKey`, `secretsmanager:GetSecretValue` (clave de firma QR), `sqs:SendMessage` (solo DLQ de Lambda), `logs:PutLogEvents`, `ec2:CreateNetworkInterface` (si accede a RDS privado) | Generación asíncrona de QR tras evento `OrderPaid` en EventBridge |
| `orion-github-actions-deploy-role` | `token.actions.githubusercontent.com` (OIDC) | Condición estricta `StringEquals` en `sub` (`repo:<org>/orionticket:ref:refs/heads/main` o `environment:lab`); permisos acotados a Terraform state S3 + provisión de recursos del proyecto | CI/CD declarativo (`terraform apply` / `destroy`) sin claves estáticas |
| `orion-apigw-vpclink-role` | `apigateway.amazonaws.com` | Administración controlada del ENI del VPC Link hacia subredes privadas | Puente privado API Gateway → Internal ALB |

---

## 3. Topología de Red VPC (Multi-AZ)

### 3.1 Direccionamiento IP (CIDR Plan)
- **VPC CIDR:** `10.20.0.0/16` (65,536 IPs) — Región objetivo: `us-east-1` (N. Virginia, ~35–50 ms desde Guatemala y disponibilidad completa de servicios).
- **Zonas de Disponibilidad:** 2 AZs activas (`us-east-1a`, `us-east-1b`) para alta disponibilidad Multi-AZ.

| Subred | AZ | CIDR | Tipo | Recursos alojados |
|---|---|---|---|---|
| `subnet-public-a` | `us-east-1a` | `10.20.1.0/24` | Pública | NAT Gateway (AZ-a) |
| `subnet-public-b` | `us-east-1b` | `10.20.2.0/24` | Pública | NAT Gateway (AZ-b, opcional en lab para ahorro; activo en prod) |
| `subnet-app-private-a` | `us-east-1a` | `10.20.11.0/24` | Privada (App) | Internal ALB (ENI), VPC Link ENI, tareas ECS Fargate, Lambda ENIs |
| `subnet-app-private-b` | `us-east-1b` | `10.20.12.0/24` | Privada (App) | Internal ALB (ENI), VPC Link ENI, tareas ECS Fargate, Lambda ENIs |
| `subnet-data-isolated-a` | `us-east-1a` | `10.20.21.0/24` | Privada Aislada (Data) | RDS PostgreSQL (Primary), ElastiCache Redis (Primary) |
| `subnet-data-isolated-b` | `us-east-1b` | `10.20.22.0/24` | Privada Aislada (Data) | RDS PostgreSQL (Standby Multi-AZ), ElastiCache Redis (Replica) |

### 3.2 Diagrama de Topología VPC

```mermaid
flowchart TB
    Internet(("Internet / Usuarios"))
    R53["Route 53 (DNS)"]
    CF["CloudFront + OAC"]
    S3Static[("S3 Privado\nSPA + Mapas")]
    Cognito["Amazon Cognito\n(JWT RS256)"]
    APIGW["API Gateway HTTP API\n(JWT Auth + Throttling)"]

    Internet --> R53
    R53 --> CF
    CF --> S3Static
    Internet --> Cognito
    Internet --> APIGW

    subgraph VPC["VPC 10.20.0.0/16 (us-east-1)"]
        subgraph PubSub["Subredes Públicas (10.20.1.0/24, 10.20.2.0/24)"]
            IGW["Internet Gateway"]
            NAT["NAT Gateway(s)"]
        end

        subgraph AppSub["Subredes Privadas App (10.20.11.0/24, 10.20.12.0/24)"]
            VPCLink["VPC Link"]
            ALB["Internal ALB"]
            ECS["ECS Fargate Tasks\n(Multi-AZ Auto Scaling)"]
            VPCE["VPC Endpoints\n(S3 & DynamoDB Gateway;\nECR, Logs, Secrets, SQS, EventBridge)"]
        end

        subgraph DataSub["Subredes Aisladas Datos (10.20.21.0/24, 10.20.22.0/24)"]
            RDS[("RDS PostgreSQL\nMulti-AZ")]
            Redis[("ElastiCache Redis\nCluster/Replication")]
        end
    end

    APIGW -->|"Private Integration"| VPCLink
    VPCLink --> ALB
    ALB --> ECS
    ECS --> RDS
    ECS --> Redis
    ECS --> VPCE
    ECS -->|"Pasarelas externas"| NAT
    NAT --> IGW
```

### 3.3 Tablas de Ruteo y VPC Endpoints
- **Route Table Pública:** `10.20.0.0/16 → local`, `0.0.0.0/0 → igw-orion`.
- **Route Table Privada App:** `10.20.0.0/16 → local`, `0.0.0.0/0 → nat-gw` (solo para llamadas salientes a pasarelas de pago externas), rutas de **Gateway Endpoints (gratis)** para **S3** y **DynamoDB** (evita tráfico y costo por NAT Gateway).
- **Route Table Aislada Datos:** `10.20.0.0/16 → local` únicamente (**sin ruta a internet ni NAT**).
- **Interface VPC Endpoints (PrivateLink):** En producción se habilitan para `ecr.api`, `ecr.dkr`, `logs`, `secretsmanager`, `sqs` y `events` para mantener el tráfico interno en la red troncal de AWS (en modo laboratorio pueden evaluarse frente al costo horario por ENI).

### 3.4 Matriz de Security Groups (Stateful Chaining)

| Security Group | Inbound permitido | Outbound permitido |
|---|---|---|
| `sg-vpclink` | Tráfico interno gestionado por API Gateway | TCP `80/443` hacia `sg-internal-alb` |
| `sg-internal-alb` | TCP `80/443` únicamente desde `sg-vpclink` | TCP `8080` hacia `sg-ecs-services` |
| `sg-ecs-services` | TCP `8080` únicamente desde `sg-internal-alb` | TCP `5432` → `sg-rds`, TCP `6379` → `sg-redis`, TCP `443` → VPC Endpoints / NAT |
| `sg-rds-postgres` | TCP `5432` únicamente desde `sg-ecs-services` y `sg-lambda-qr` | Sin tráfico saliente requerido |
| `sg-redis-cache` | TCP `6379` únicamente desde `sg-ecs-services` | Sin tráfico saliente requerido |
| `sg-lambda-qr` | Ninguno (invocada por EventBridge) | TCP `5432` → `sg-rds`, TCP `443` → S3/KMS/Secrets |
