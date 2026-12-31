# 06 — Diagramas de Arquitectura y UML (OrionTicket v2)

Este documento reúne los diagramas de ingeniería de la **Fase 0**: Casos de Uso, Secuencia, Actividades, Clases de Dominio y Despliegue Cloud-Native en AWS.

---

## 1. Diagrama de Casos de Uso

```mermaid
flowchart LR
    SA(["Platform Super Admin"])
    OA(["Organizer Admin"])
    BY(["Buyer / Comprador"])
    DV(["Door Validator"])
    SYS(["EventBridge / Lambda"])

    subgraph Platform["OrionTicket v2 — Plataforma SaaS Multi-Tenant"]
        UC1["UC-01 Gestionar Tenants y Marca Blanca"]
        UC2["UC-02 Crear y Publicar Eventos / Sesiones"]
        UC3["UC-03 Configurar Inventario Híbrido\n(Asientos Físicos + Admisión General)"]
        UC4["UC-04 Subir Mapa de Asientos a S3/CloudFront"]
        UC5["UC-05 Autenticarse vía Cognito (JWT RS256)"]
        UC6["UC-06 Ingresar a Sala de Espera Virtual"]
        UC7["UC-07 Reservar Entradas (Hold 10 min en Redis)"]
        UC8["UC-08 Pagar Orden con Idempotencia (SQS)"]
        UC9["UC-09 Emitir Boleto QR Asíncrono (S3 Privado)"]
        UC10["UC-10 Descargar Boleto vía Presigned URL"]
        UC11["UC-11 Validar QR en Puerta (First-Scan-Wins)"]
    end

    SA --> UC1
    SA --> UC5

    OA --> UC2
    OA --> UC3
    OA --> UC4
    OA --> UC5

    BY --> UC5
    BY --> UC6
    BY --> UC7
    BY --> UC8
    BY --> UC10

    SYS --> UC9
    UC8 -.->|"dispara OrderPaid"| UC9

    DV --> UC5
    DV --> UC11
```

---

## 2. Diagramas de Secuencia (Flujos Críticos)

### 2.1 Sala de Espera Virtual + Reserva Híbrida (Cero Sobreventa)

```mermaid
sequenceDiagram
    autonumber
    actor Buyer as Comprador (SPA)
    participant APIGW as API Gateway (HTTP API + Cognito Auth)
    participant ECS as ECS Fargate (Waiting Room & Inventory)
    participant DDB as DynamoDB (Waiting Room + TTL)
    participant Redis as ElastiCache Redis
    participant RDS as RDS PostgreSQL (Multi-AZ)

    Buyer->>APIGW: POST /v2/sessions/{id}/waiting-room/join (Bearer JWT)
    APIGW->>APIGW: Valida firma JWT RS256 (Cognito JWKS)
    APIGW->>ECS: Reenvía vía VPC Link + Internal ALB
    ECS->>DDB: PutItem (status=WAITING, ttl=now+900s)
    DDB-->>ECS: queue_token + position
    ECS-->>Buyer: 201 Created (queue_token, status=WAITING)

    Note over DDB,ECS: Worker de admisión promueve lote FIFO (WAITING -> ADMITTED)

    Buyer->>APIGW: POST /v2/reservations (Bearer JWT, X-Queue-Token)
    APIGW->>ECS: Forward request
    ECS->>DDB: Query GSI1 (valida queue_token == ADMITTED)
    DDB-->>ECS: Token válido y vigente

    alt Asientos Físicos (SEATED)
        ECS->>Redis: Lua / SET lock:seat:{tenant}:{session}:{seat} NX EX 600
    else Tickets Sueltos (GENERAL_ADMISSION)
        ECS->>Redis: EVALSHA (verifica total-reserved-sold >= qty; HINCRBY reserved qty)
    end

    alt Bloqueo exitoso en Redis
        Redis-->>ECS: OK (TTL = 600s)
        ECS->>RDS: BEGIN TX -> Insert reservation (HOLD_ACTIVE) + lock rows -> COMMIT
        RDS-->>ECS: reservation_id, expires_at
        ECS-->>Buyer: 201 Created (HOLD_ACTIVE, 10 min)
    else Conflicto de concurrencia (asiento ocupado o sin cupo)
        Redis-->>ECS: NIL / INSUFFICIENT_CAPACITY
        ECS-->>Buyer: 409 Conflict (SEAT_ALREADY_LOCKED / SOLD_OUT)
    end
```

### 2.2 Checkout Idempotente, Amortiguación SQS y Emisión Serverless de QR

```mermaid
sequenceDiagram
    autonumber
    actor Buyer as Comprador (SPA)
    participant APIGW as API Gateway
    participant Orders as ECS Fargate (Orders/Payments)
    participant SQS as Amazon SQS (+ DLQ)
    participant RDS as RDS PostgreSQL (Multi-AZ)
    participant EB as Amazon EventBridge
    participant Lambda as AWS Lambda (QR Generator)
    participant S3 as S3 Privado (KMS)

    Buyer->>APIGW: POST /v2/orders/{id}/payments (Idempotency-Key)
    APIGW->>Orders: Forward request
    Orders->>RDS: Verifica Idempotency-Key + hold vigente
    Orders->>SQS: SendMessage (OrderPaymentRequested)
    Orders-->>Buyer: 202 Accepted (paymentStatus=PROCESSING)

    SQS->>Orders: Consume mensaje (Worker ECS)
    Orders->>Orders: Confirma cobro en Pasarela externa (idempotente)
    Orders->>RDS: BEGIN TX -> Order=PAID, Seat=SOLD / GA sold++, Reservation=CONFIRMED -> COMMIT
    Orders->>EB: PutEvents (detail-type: OrderPaid, tenant_id, order_id)
    Orders->>SQS: DeleteMessage

    Note over SQS: Si falla 3 veces -> mensaje pasa a SQS DLQ + Alarma CloudWatch

    EB->>Lambda: Invoca función asíncrona (OrderPaid)
    Lambda->>Lambda: Genera QR firmado criptográficamente
    Lambda->>S3: PutObject (tenants/{tenant_id}/tickets/{ticket_id}.png)
    Lambda->>RDS: Insert/Update Ticket (status=ISSUED, s3_object_key)

    Buyer->>APIGW: GET /v2/tickets/{ticketId}/download-url
    APIGW->>Orders: Verifica holder_sub == jwt.sub y tenant_id
    Orders->>S3: Genera Presigned URL (expiración 300s)
    Orders-->>Buyer: 200 OK (presignedUrl)
    Buyer->>S3: GET presignedUrl (descarga directa segura)
```

---

## 3. Diagrama de Actividades (Ciclo de Compra bajo Alta Demanda)

```mermaid
flowchart TD
    Start(["Inicio: Comprador abre evento"]) --> LoadMap["Cargar SPA y mapa de asientos\n(CloudFront + S3)"]
    LoadMap --> Auth{"¿JWT Cognito\nválido?"}
    Auth -- "No" --> Login["Iniciar sesión / Registro\nen Amazon Cognito"]
    Login --> Auth
    Auth -- "Sí" --> CheckWR{"¿Evento con Sala\nde Espera activa?"}
    CheckWR -- "Sí" --> JoinWR["Ingresar a cola DynamoDB\n(TTL automático)"]
    JoinWR --> Admitted{"¿Estado\nADMITTED?"}
    Admitted -- "No (WAITING)" --> Wait["Esperar turno / Polling"]
    Wait --> Admitted
    Admitted -- "Sí" --> Select["Seleccionar asientos físicos\ny/o tickets sueltos"]
    CheckWR -- "No" --> Select

    Select --> LockRedis["Adquirir bloqueo atómico en Redis\n(SET NX EX 600 / Script Lua)"]
    LockRedis --> LockOK{"¿Bloqueo\nexitoso?"}
    LockOK -- "No (409)" --> Select
    LockOK -- "Sí" --> HoldActive["Reserva HOLD_ACTIVE\n(Ventana de 10 minutos)"]

    HoldActive --> PayInTime{"¿Paga antes de\n10 minutos?"}
    PayInTime -- "No (Timeout)" --> Expire["TTL expira en Redis;\nReserva -> EXPIRED;\nInventario liberado"]
    Expire --> EndFail(["Fin: Reserva expirada"])

    PayInTime -- "Sí" --> PayReq["Enviar pago con\nIdempotency-Key -> SQS"]
    PayReq --> PayOK{"¿Cobro\naprobado?"}
    PayOK -- "No" --> RetryOrFail["Fallo pago / DLQ tras 3 reintentos"]
    RetryOrFail --> EndFail
    PayOK -- "Sí" --> CommitRDS["Transacción ACID en RDS:\nOrder=PAID, Seat=SOLD"]
    CommitRDS --> EmitEB["Publicar OrderPaid\nen EventBridge"]
    EmitEB --> GenQR["Lambda genera QR y guarda\nen S3 privado cifrado"]
    GenQR --> Download["Comprador solicita\nS3 Presigned URL (5 min)"]
    Download --> EndOK(["Fin: Boleto digital entregado"])
```

---

## 4. Diagrama de Clases de Dominio

```mermaid
classDiagram
    class Tenant {
        +UUID tenantId
        +String slug
        +String name
        +TenantStatus status
        +BrandingConfig branding
        +suspend()
    }

    class Event {
        +UUID eventId
        +UUID tenantId
        +String title
        +EventStatus status
        +boolean waitingRoomEnabled
        +publish()
        +cancel()
    }

    class EventSession {
        +UUID sessionId
        +UUID tenantId
        +UUID eventId
        +UUID venueId
        +Instant startsAt
        +Instant salesOpenAt
    }

    class InventoryZone {
        <<abstract>>
        +UUID zoneId
        +UUID tenantId
        +UUID sessionId
        +String name
        +Money unitPrice
        +int totalCapacity
        +int reservedCount
        +int soldCount
        +long version
        +availableCapacity() int
    }

    class PhysicalSeat {
        +UUID seatId
        +UUID zoneId
        +String sectionCode
        +String rowLabel
        +String seatNumber
        +SeatStatus status
        +lock(UUID reservationId)
        +markSold()
        +release()
    }

    class Reservation {
        +UUID reservationId
        +UUID tenantId
        +UUID sessionId
        +UUID buyerSub
        +ReservationStatus status
        +Instant expiresAt
        +isExpired(Instant now) boolean
        +confirm()
        +expire()
    }

    class Order {
        +UUID orderId
        +UUID tenantId
        +UUID reservationId
        +UUID buyerSub
        +String idempotencyKey
        +OrderStatus status
        +Money subtotal
        +Money serviceFee
        +Money total
        +markPaid()
        +markFailed()
    }

    class Payment {
        +UUID paymentId
        +UUID orderId
        +String idempotencyKey
        +String provider
        +String providerTxRef
        +PaymentStatus status
        +Money amount
    }

    class Ticket {
        +UUID ticketId
        +UUID tenantId
        +UUID orderId
        +UUID holderSub
        +String qrPayloadHash
        +String s3ObjectKey
        +TicketStatus status
        +validateAndUse()
        +invalidate()
    }

    Tenant "1" --> "0..*" Event : owns
    Event "1" --> "1..*" EventSession : schedules
    EventSession "1" --> "1..*" InventoryZone : defines
    InventoryZone "1" --> "0..*" PhysicalSeat : contains (SEATED)
    EventSession "1" --> "0..*" Reservation : holds
    Reservation "1" --> "0..1" Order : converts to
    Order "1" --> "1..*" Payment : paid by
    Order "1" --> "1..*" Ticket : issues
```

---

## 5. Diagrama de Despliegue Cloud-Native en AWS

```mermaid
flowchart TB
    User(("Usuarios / Compradores\ny Organizadores"))
    GHA["GitHub Actions\n(OIDC -> STS AssumeRole)"]
    TFState[("S3 Terraform State\n+ State Lock")]

    subgraph Edge["Capa de Borde y Seguridad Perimetral"]
        R53["Amazon Route 53"]
        CF["Amazon CloudFront\n(HTTPS + OAC)"]
        S3SPA[("S3 Privado\nFrontend SPA + Mapas")]
        Cognito["Amazon Cognito\n(User Pool JWT RS256)"]
        APIGW["API Gateway\n(HTTP API + JWT Auth +\nRate Limiting)"]
    end

    subgraph VPC["AWS VPC 10.20.0.0/16 (Multi-AZ: us-east-1a / us-east-1b)"]
        subgraph Public["Subredes Públicas"]
            IGW["Internet Gateway"]
            NAT["NAT Gateway"]
        end

        subgraph PrivateApp["Subredes Privadas de Aplicación"]
            VPCLink["VPC Link"]
            ALB["Internal ALB"]
            ECS["Amazon ECS Fargate\n(Auto Scaling Multi-AZ)"]
            VPCE["VPC Endpoints\n(S3, DynamoDB, ECR, Logs, Secrets)"]
        end

        subgraph PrivateData["Subredes Aisladas de Datos"]
            RDSPrim[("RDS PostgreSQL\nPrimary (AZ-a)")]
            RDSStdby[("RDS PostgreSQL\nStandby (AZ-b)")]
            Redis[("ElastiCache for Redis\n(SET NX EX + Lua)")]
        end
    end

    subgraph AsyncServerless["Capa Serverless, Concurrencia y Eventos"]
        DDB[("Amazon DynamoDB\nWaiting Room + TTL")]
        SQS["Amazon SQS\n(Orders/Payments)"]
        DLQ["Amazon SQS DLQ"]
        EB["Amazon EventBridge\n(Bus de Dominio)"]
        Lambda["AWS Lambda\n(Generador QR)"]
        S3Tickets[("S3 Privado Boletos QR\n(KMS + Presigned URLs)")]
    end

    subgraph Ops["Observabilidad y Secretos"]
        CW["Amazon CloudWatch\n(Logs, p95/p99, Alarmas)"]
        SM["AWS Secrets Manager\n+ AWS KMS"]
    end

    User --> R53 --> CF --> S3SPA
    User --> Cognito
    User --> APIGW
    APIGW --> VPCLink --> ALB --> ECS

    ECS --> Redis
    ECS --> RDSPrim
    RDSPrim -.->|"Replicación Síncrona Multi-AZ"| RDSStdby
    ECS --> DDB
    ECS --> SQS
    SQS -.->|"maxReceiveCount=3"| DLQ
    ECS --> EB --> Lambda --> S3Tickets
    Lambda --> RDSPrim
    ECS -.->|"Presigned URL"| S3Tickets
    ECS --> NAT --> IGW

    ECS --> CW
    Lambda --> CW
    APIGW --> CW
    ECS --> SM
    Lambda --> SM

    GHA -->|"Terraform Apply/Destroy"| TFState
    GHA -.->|"Provisiona Stack"| VPC
```
