# 02 — Modelo de Datos Híbrido y Diccionario de Datos (OrionTicket v2)

> **Motores de Persistencia:**  
> 1. **Amazon RDS PostgreSQL 16 (Multi-AZ):** Fuente de la verdad ACID para entidades de negocio, inventario confirmado, órdenes, pagos y boletos.  
> 2. **Amazon DynamoDB:** Estado efímero de alta escritura para la Sala de Espera Virtual y tokens de turno con expiración automática por TTL.  
> 3. **Amazon ElastiCache for Redis:** Capa de bloqueo atómico en memoria (`SET NX EX` y scripts Lua) para inventario híbrido.

---

## 1. Modelo Entidad-Relación (RDS PostgreSQL Multi-AZ)

> **Regla de Multi-Tenancy:** Toda tabla de negocio posee `tenant_id UUID NOT NULL` e índices compuestos iniciando por `(tenant_id, ...)` para garantizar aislamiento lógico y consultas eficientes.

```mermaid
erDiagram
    TENANTS ||--o{ EVENTS : "owns"
    TENANTS ||--o{ VENUES : "owns"
    TENANTS ||--o{ ORDERS : "scopes"
    VENUES ||--o{ EVENT_SESSIONS : "hosts"
    EVENTS ||--o{ EVENT_SESSIONS : "has"
    EVENT_SESSIONS ||--o{ INVENTORY_ZONES : "defines"
    INVENTORY_ZONES ||--o{ PHYSICAL_SEATS : "contains (if SEATED)"
    EVENT_SESSIONS ||--o{ RESERVATIONS : "holds"
    RESERVATIONS ||--o{ RESERVATION_ITEMS : "includes"
    RESERVATIONS ||--o| ORDERS : "converts_to"
    ORDERS ||--o{ ORDER_ITEMS : "contains"
    ORDERS ||--o{ PAYMENTS : "paid_by"
    ORDERS ||--o{ TICKETS : "issues"
    TICKETS ||--o{ ACCESS_LOGS : "validated_in"

    TENANTS {
        uuid tenant_id PK
        varchar slug UK
        varchar name
        varchar status
        jsonb branding_config
        timestamptz created_at
    }

    VENUES {
        uuid venue_id PK
        uuid tenant_id FK
        varchar name
        varchar city
        varchar country
        text seat_map_s3_key
        timestamptz created_at
    }

    EVENTS {
        uuid event_id PK
        uuid tenant_id FK
        varchar title
        varchar category
        varchar status
        boolean waiting_room_enabled
        timestamptz created_at
        timestamptz updated_at
    }

    EVENT_SESSIONS {
        uuid session_id PK
        uuid tenant_id FK
        uuid event_id FK
        uuid venue_id FK
        timestamptz starts_at
        timestamptz ends_at
        timestamptz sales_open_at
        varchar status
    }

    INVENTORY_ZONES {
        uuid zone_id PK
        uuid tenant_id FK
        uuid session_id FK
        varchar name
        varchar inventory_type "SEATED | GENERAL_ADMISSION"
        numeric unit_price
        char currency "GTQ | USD"
        int total_capacity
        int reserved_count
        int sold_count
        bigint version "Optimistic locking"
    }

    PHYSICAL_SEATS {
        uuid seat_id PK
        uuid tenant_id FK
        uuid zone_id FK
        varchar section_code
        varchar row_label
        varchar seat_number
        varchar status "AVAILABLE | LOCKED | SOLD"
        uuid current_reservation_id
        bigint version
    }

    RESERVATIONS {
        uuid reservation_id PK
        uuid tenant_id FK
        uuid session_id FK
        uuid buyer_sub "Cognito sub"
        varchar status "HOLD_ACTIVE | CONFIRMED | EXPIRED | RELEASED"
        timestamptz expires_at
        timestamptz created_at
    }

    RESERVATION_ITEMS {
        uuid reservation_item_id PK
        uuid reservation_id FK
        uuid zone_id FK
        uuid seat_id FK "NULL si GENERAL_ADMISSION"
        int quantity
        numeric unit_price_snapshot
    }

    ORDERS {
        uuid order_id PK
        uuid tenant_id FK
        uuid reservation_id FK
        uuid buyer_sub "Cognito sub"
        varchar idempotency_key UK
        varchar status "PENDING_PAYMENT | PAID | FAILED | CANCELED"
        numeric subtotal_amount
        numeric service_fee_amount
        numeric total_amount
        char currency
        timestamptz created_at
        timestamptz paid_at
    }

    ORDER_ITEMS {
        uuid order_item_id PK
        uuid order_id FK
        uuid zone_id FK
        uuid seat_id FK "NULL si GENERAL_ADMISSION"
        int quantity
        numeric unit_price
    }

    PAYMENTS {
        uuid payment_id PK
        uuid tenant_id FK
        uuid order_id FK
        varchar idempotency_key UK
        varchar provider
        varchar provider_tx_ref
        varchar status "INITIATED | AUTHORIZED | CAPTURED | FAILED"
        numeric amount
        char currency
        timestamptz created_at
    }

    TICKETS {
        uuid ticket_id PK
        uuid tenant_id FK
        uuid order_id FK
        uuid session_id FK
        uuid zone_id FK
        uuid seat_id FK "NULL si GENERAL_ADMISSION"
        uuid holder_sub
        varchar qr_payload_hash UK
        text s3_object_key
        varchar status "ISSUED | USED | CANCELED | INVALIDATED"
        timestamptz issued_at
        timestamptz used_at
    }

    ACCESS_LOGS {
        uuid access_log_id PK
        uuid tenant_id FK
        uuid ticket_id FK
        uuid validator_sub
        varchar scan_result "VALID | ALREADY_USED | INVALID | WRONG_TENANT"
        timestamptz scanned_at
    }
```

### Restricciones ACID críticas en PostgreSQL (Cero Sobreventa)
- `inventory_zones`: `CHECK (reserved_count >= 0 AND sold_count >= 0 AND (reserved_count + sold_count) <= total_capacity)`.
- `physical_seats`: `UNIQUE (zone_id, section_code, row_label, seat_number)` + `CHECK (status IN ('AVAILABLE', 'LOCKED', 'SOLD'))`.
- `tickets`: `UNIQUE (session_id, seat_id) WHERE seat_id IS NOT NULL AND status IN ('ISSUED', 'USED')` (índice único parcial que impide físicamente emitir dos boletos activos para el mismo asiento).
- `orders` y `payments`: `UNIQUE (tenant_id, idempotency_key)`.

---

## 2. Modelo NoSQL — Amazon DynamoDB (Sala de Espera Virtual)

### Tabla: `orionticket_waiting_room`
- **Modo de capacidad:** On-Demand (absorbe picos de *flash sales* sin aprovisionamiento previo).
- **Atributo TTL habilitado:** `ttl` (epoch en segundos; limpieza automática sin costo de WCU).

| Atributo | Tipo | Clave / Rol | Descripción |
|---|---|---|---|
| `pk` | String (`S`) | Partition Key | `EVENT#<tenant_id>#<session_id>` |
| `sk` | String (`S`) | Sort Key | `USER#<buyer_sub>` |
| `queue_token` | String (`S`) | Atributo / GSI1PK | Token opaco firmado (UUID/JWT corto) usado en el header `X-Queue-Token` |
| `queue_position` | Number (`N`) | Atributo | Número secuencial aproximado de entrada |
| `status` | String (`S`) | Atributo / GSI2PK | `WAITING`, `ADMITTED`, `EXPIRED`, `COMPLETED` |
| `enqueued_at` | Number (`N`) | GSI2SK | Timestamp epoch (ms) para ordenamiento FIFO en admisión |
| `admitted_at` | Number (`N`) | Atributo | Timestamp en que el usuario recibió pase al checkout |
| `ttl` | Number (`N`) | TTL Attribute | Epoch (segundos) de expiración automática (ej. `admitted_at + 900s`) |

**Índices Secundarios Globales (GSI):**
- `GSI1 (TokenLookupIndex)`: `PK = queue_token` — validación en O(1) del `X-Queue-Token` al reservar.
- `GSI2 (AdmissionOrderIndex)`: `PK = pk + "#" + status`, `SK = enqueued_at` — permite al worker de admisión promover lotes FIFO (`WAITING → ADMITTED`).

---

## 3. Esquema en Memoria — Amazon ElastiCache for Redis

| Patrón de Clave | Estructura | TTL | Operación Atómica | Propósito |
|---|---|---|---|---|
| `lock:seat:{tenant_id}:{session_id}:{seat_id}` | String (`reservation_id:buyer_sub`) | `600s` (10 min) | `SET key val NX EX 600` (o script Lua multi-seat) | Bloqueo exclusivo de asiento físico |
| `inv:ga:{tenant_id}:{session_id}:{zone_id}` | Hash (`total`, `reserved`, `sold`) | Sin TTL durante venta | Script Lua `EVALSHA` (verifica `total - reserved - sold >= qty` y suma a `reserved`) | Descuento atómico de tickets sueltos en milisegundos |
| `hold:meta:{reservation_id}` | Hash (`tenant_id`, `session_id`, `buyer_sub`, `items_json`) | `610s` | `HSET` + `EXPIRE` | Metadatos rápidos para validación de checkout y liberación |
| `idem:{tenant_id}:{idempotency_key}` | String (JSON response / status `IN_PROGRESS`) | `86400s` (24h) | `SET NX EX` | Caché rápida de idempotencia complementaria al constraint único en RDS |

---

## 4. Diccionario de Datos (Data Dictionary)

### 4.1 `tenants`
| Columna | Tipo | Nulo | Restricciones | Descripción |
|---|---|---|---|---|
| `tenant_id` | `UUID` | NO | PK | Identificador global único del organizador |
| `slug` | `VARCHAR(64)` | NO | UNIQUE | Subdominio / identificador URL amigable |
| `name` | `VARCHAR(160)` | NO | — | Razón social o nombre comercial |
| `status` | `VARCHAR(20)` | NO | `ACTIVE`, `SUSPENDED` | Estado operativo del tenant |
| `branding_config` | `JSONB` | NO | Default `{}` | Colores, URL de logo en CloudFront, dominio custom |
| `created_at` | `TIMESTAMPTZ` | NO | Default `NOW()` | Fecha de alta |

### 4.2 `events` y `event_sessions`
| Tabla | Columna | Tipo | Nulo | Descripción |
|---|---|---|---|---|
| `events` | `event_id` | `UUID` | NO (PK) | Identificador del evento |
| `events` | `tenant_id` | `UUID` | NO (FK) | Tenant propietario |
| `events` | `title` | `VARCHAR(200)` | NO | Nombre público del evento |
| `events` | `category` | `VARCHAR(50)` | NO | Concierto, deportes, teatro, conferencia, etc. |
| `events` | `status` | `VARCHAR(24)` | NO | `DRAFT`, `PUBLISHED`, `SOLD_OUT`, `CANCELED` |
| `events` | `waiting_room_enabled` | `BOOLEAN` | NO | Activa protección por sala de espera DynamoDB |
| `event_sessions` | `session_id` | `UUID` | NO (PK) | Función o fecha específica del evento |
| `event_sessions` | `venue_id` | `UUID` | NO (FK) | Recinto asignado |
| `event_sessions` | `starts_at` | `TIMESTAMPTZ` | NO | Inicio del evento (UTC) |
| `event_sessions` | `sales_open_at` | `TIMESTAMPTZ` | NO | Inicio de venta / flash sale (UTC) |

### 4.3 `inventory_zones` y `physical_seats`
| Tabla | Columna | Tipo | Nulo | Descripción |
|---|---|---|---|---|
| `inventory_zones` | `zone_id` | `UUID` | NO (PK) | Identificador de zona/localidad |
| `inventory_zones` | `inventory_type` | `VARCHAR(24)` | NO | `SEATED` (asientos físicos) o `GENERAL_ADMISSION` (tickets sueltos) |
| `inventory_zones` | `unit_price` | `NUMERIC(12,2)` | NO | Precio unitario de la zona (`>= 0`) |
| `inventory_zones` | `currency` | `CHAR(3)` | NO | Código ISO 4217 (`GTQ`, `USD`) |
| `inventory_zones` | `total_capacity` | `INTEGER` | NO | Cupo máximo de la zona (`> 0`) |
| `inventory_zones` | `reserved_count` | `INTEGER` | NO | Cantidad actualmente en hold temporal |
| `inventory_zones` | `sold_count` | `INTEGER` | NO | Cantidad confirmada/vendida |
| `inventory_zones` | `version` | `BIGINT` | NO | Control de concurrencia optimista (`@Version`) |
| `physical_seats` | `seat_id` | `UUID` | NO (PK) | Identificador único del asiento |
| `physical_seats` | `section_code` | `VARCHAR(32)` | NO | Código de sección/bloque |
| `physical_seats` | `row_label` | `VARCHAR(16)` | NO | Etiqueta de fila (ej. `A`, `B`, `12`) |
| `physical_seats` | `seat_number` | `VARCHAR(16)` | NO | Número de asiento en la fila |
| `physical_seats` | `status` | `VARCHAR(16)` | NO | `AVAILABLE`, `LOCKED`, `SOLD` |

### 4.4 `reservations`, `orders`, `payments` y `tickets`
| Tabla | Columna | Tipo | Nulo | Descripción |
|---|---|---|---|---|
| `reservations` | `reservation_id` | `UUID` | NO (PK) | Identificador de la reserva temporal |
| `reservations` | `buyer_sub` | `UUID` | NO | `sub` del usuario en Amazon Cognito |
| `reservations` | `status` | `VARCHAR(20)` | NO | `HOLD_ACTIVE`, `CONFIRMED`, `EXPIRED`, `RELEASED` |
| `reservations` | `expires_at` | `TIMESTAMPTZ` | NO | Timestamp exacto de vencimiento (`created_at + 10 min`) |
| `orders` | `order_id` | `UUID` | NO (PK) | Identificador de la orden |
| `orders` | `idempotency_key` | `VARCHAR(128)` | NO | Clave única de idempotencia provista por el cliente |
| `orders` | `status` | `VARCHAR(24)` | NO | `PENDING_PAYMENT`, `PAID`, `FAILED`, `CANCELED` |
| `orders` | `total_amount` | `NUMERIC(12,2)` | NO | `subtotal_amount + service_fee_amount` |
| `payments` | `payment_id` | `UUID` | NO (PK) | Identificador del intento/transacción de pago |
| `payments` | `provider_tx_ref` | `VARCHAR(128)` | SÍ | Referencia externa de la pasarela |
| `tickets` | `ticket_id` | `UUID` | NO (PK) | Identificador único del boleto emitido |
| `tickets` | `qr_payload_hash` | `VARCHAR(128)` | NO (UK) | Hash SHA-256 del payload firmado del QR |
| `tickets` | `s3_object_key` | `TEXT` | NO | Ruta privada en S3 (`tenants/{tenant_id}/tickets/{ticket_id}.png` o `.pdf`) |
| `tickets` | `status` | `VARCHAR(20)` | NO | `ISSUED`, `USED`, `CANCELED`, `INVALIDATED` |
