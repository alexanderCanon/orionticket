# 03 — Contrato de API REST (OrionTicket v2)

> **Base URL (Producción/Lab):** `https://api.orionticket.example.com/v2`  
> **Puerta de entrada:** Amazon API Gateway (HTTP API v2) + Cognito JWT Authorizer (RS256) + VPC Link → Internal ALB → ECS Fargate.  
> **Formato:** `application/json; charset=utf-8` | **Fechas:** ISO-8601 UTC (`2026-11-28T20:00:00Z`) | **IDs:** UUID v4.

---

## 1. Headers Estándar

### 1.1 Headers de Petición (Request)
| Header | Obligatorio | Uso |
|---|---|---|
| `Authorization` | En endpoints protegidos | `Bearer <cognito_jwt_rs256>` validado en API Gateway |
| `X-Tenant-Id` | En endpoints públicos multi-tenant | UUID del organizador (en endpoints autenticados de admin/validator prevalece el claim `custom:tenant_id` del JWT) |
| `Idempotency-Key` | Sí en `POST /orders` y `POST /payments` | UUID v4 generado por el cliente para garantizar operaciones sin duplicados (ventana de 24h) |
| `X-Queue-Token` | Sí si `waiting_room_enabled = true` | Token de turno emitido por la Sala de Espera Virtual (DynamoDB) |
| `X-Correlation-Id` | Opcional (generado por Gateway si falta) | Trazabilidad extremo a extremo en CloudWatch Logs |
| `Content-Type` | Sí en `POST`/`PUT`/`PATCH` | `application/json` |

### 1.2 Headers de Respuesta (Response)
| Header | Descripción |
|---|---|
| `X-Correlation-Id` | Eco del identificador de correlación de la petición |
| `X-RateLimit-Limit` | Límite de peticiones por ventana (API Gateway throttling) |
| `X-RateLimit-Remaining` | Peticiones restantes en la ventana actual |
| `Retry-After` | Segundos de espera sugeridos ante `429 Too Many Requests` o `503 Service Unavailable` |
| `Cache-Control` | `public, max-age=60` en catálogo; `no-store` en reservas, órdenes, pagos y Presigned URLs |

---

## 2. Catálogo de Códigos HTTP y Formato de Error

### 2.1 Códigos HTTP Estándar
| Código | Significado | Cuándo se devuelve |
|---|---|---|
| `200 OK` | Éxito síncrono | Consultas (`GET`), validaciones QR, respuestas idempotentes ya procesadas |
| `201 Created` | Recurso creado | Creación de tenant, evento, reserva (`HOLD_ACTIVE`) u orden |
| `202 Accepted` | Encolado asíncrono | Pago recibido y enviado a SQS para procesamiento asíncrono |
| `204 No Content` | Éxito sin cuerpo | Liberación explícita de reserva (`DELETE /reservations/{id}`) |
| `400 Bad Request` | Error de validación | Payload malformado, campos faltantes o tipos inválidos |
| `401 Unauthorized` | No autenticado | Falta JWT, firma RS256 inválida o token expirado (rechazado por API Gateway) |
| `403 Forbidden` | Sin permisos | Rol insuficiente, `tenant_id` no coincide o `X-Queue-Token` no admitido |
| `404 Not Found` | No encontrado | Recurso inexistente o perteneciente a otro tenant (aislamiento opaco) |
| `409 Conflict` | Conflicto de estado / concurrencia | Asiento ya bloqueado/vendido, sin cupo GA, reserva expirada, boleto `ALREADY_USED` o conflicto de `Idempotency-Key` con payload distinto |
| `422 Unprocessable Entity` | Regla de negocio violada | Cantidad > máximo por compra, evento aún no abierto a venta |
| `429 Too Many Requests` | Throttling / Rate Limit | Límite de API Gateway excedido o usuario aún en espera en sala virtual |
| `500 / 503` | Error interno / No disponible | Fallo inesperado o dependencia temporalmente degradada |

### 2.2 Estructura Estándar de Error (RFC 7807 / Problem Details)
```json
{
  "type": "https://api.orionticket.example.com/errors/seat-already-locked",
  "title": "Seat Already Locked",
  "status": 409,
  "code": "SEAT_ALREADY_LOCKED",
  "detail": "One or more requested seats are currently held or sold.",
  "instance": "/v2/reservations",
  "correlationId": "c7a9d340-8b2f-4e1a-9d6c-3b1f2e4a5b6c",
  "timestamp": "2026-11-28T00:35:00Z",
  "errors": [
    { "field": "seatIds[0]", "message": "Seat A-12 is not available" }
  ]
}
```

---

## 3. Endpoints por Dominio

### 3.1 Tenants y Administración SaaS
| Método | Ruta | Auth / Rol | Códigos HTTP | Descripción |
|---|---|---|---|---|
| `POST` | `/v2/tenants` | `ROLE_SUPER_ADMIN` | `201`, `400`, `401`, `403`, `409` | Crea un nuevo organizador (`tenant_id`, slug, branding) |
| `GET` | `/v2/tenants/{tenantId}` | `ROLE_SUPER_ADMIN`, `ROLE_ORGANIZER_ADMIN` (propio) | `200`, `401`, `403`, `404` | Consulta configuración del tenant |
| `PATCH` | `/v2/tenants/{tenantId}/status` | `ROLE_SUPER_ADMIN` | `200`, `400`, `403`, `404` | Activa o suspende un tenant |

### 3.2 Catálogo, Eventos y Mapas de Asientos
| Método | Ruta | Auth / Rol | Códigos HTTP | Descripción |
|---|---|---|---|---|
| `GET` | `/v2/catalog/events` | Público (`X-Tenant-Id` opcional) | `200`, `400` | Lista eventos publicados con paginación (`page`, `size`, `category`, `city`) |
| `GET` | `/v2/catalog/events/{eventId}` | Público | `200`, `404` | Detalle del evento, sesiones y URL de CloudFront del mapa de asientos |
| `POST` | `/v2/events` | `ROLE_ORGANIZER_ADMIN` | `201`, `400`, `401`, `403` | Crea un evento dentro del `tenant_id` del token |
| `POST` | `/v2/events/{eventId}/sessions` | `ROLE_ORGANIZER_ADMIN` | `201`, `400`, `403`, `404` | Crea una función/fecha y configura zonas `SEATED` y `GENERAL_ADMISSION` |
| `POST` | `/v2/events/{eventId}/publish` | `ROLE_ORGANIZER_ADMIN` | `200`, `403`, `404`, `409` | Publica el evento e inicializa contadores de inventario en Redis |

### 3.3 Sala de Espera Virtual (DynamoDB)
| Método | Ruta | Auth / Rol | Códigos HTTP | Descripción |
|---|---|---|---|---|
| `POST` | `/v2/sessions/{sessionId}/waiting-room/join` | `ROLE_BUYER` | `201`, `200`, `401`, `404` | Ingresa al usuario a la cola virtual; retorna `queueToken`, `status` y `estimatedWaitSeconds` |
| `GET` | `/v2/sessions/{sessionId}/waiting-room/status` | `ROLE_BUYER` | `200`, `401`, `404` | Consulta posición actual y estado (`WAITING` / `ADMITTED` / `EXPIRED`) |

### 3.4 Inventario Híbrido y Reservas (ElastiCache Redis + RDS)
| Método | Ruta | Auth / Rol | Headers clave | Códigos HTTP | Descripción |
|---|---|---|---|---|---|
| `GET` | `/v2/sessions/{sessionId}/availability` | Público / `ROLE_BUYER` | `X-Tenant-Id` | `200`, `404` | Disponibilidad en tiempo real (asientos y cupos GA) leída desde Redis |
| `POST` | `/v2/reservations` | `ROLE_BUYER` | `X-Queue-Token` (si aplica) | `201`, `400`, `401`, `403`, `409`, `422`, `429` | Bloquea atómicamente asientos físicos (`SET NX EX 600`) o tickets sueltos (Lua) por 10 minutos |
| `GET` | `/v2/reservations/{reservationId}` | `ROLE_BUYER` (dueño) | — | `200`, `401`, `403`, `404` | Estado del hold y tiempo restante (`expiresAt`) |
| `DELETE` | `/v2/reservations/{reservationId}` | `ROLE_BUYER` (dueño) | — | `204`, `401`, `403`, `404`, `409` | Libera anticipadamente el bloqueo en Redis y RDS |

#### Ejemplo `POST /v2/reservations` (Inventario Híbrido)
```json
{
  "sessionId": "8f2b9d10-1234-4a5b-9c8d-000000000001",
  "items": [
    {
      "zoneId": "a1111111-1111-4111-8111-111111111111",
      "inventoryType": "SEATED",
      "seatIds": [
        "b2222222-2222-4222-8222-222222222201",
        "b2222222-2222-4222-8222-222222222202"
      ]
    },
    {
      "zoneId": "c3333333-3333-4333-8333-333333333333",
      "inventoryType": "GENERAL_ADMISSION",
      "quantity": 2
    }
  ]
}
```
**Respuesta `201 Created`:**
```json
{
  "reservationId": "d4444444-4444-4444-8444-444444444444",
  "status": "HOLD_ACTIVE",
  "expiresAt": "2026-11-28T00:45:00Z",
  "ttlSeconds": 600,
  "totalAmount": 1450.00,
  "currency": "GTQ"
}
```

### 3.5 Órdenes y Pagos Idempotentes (SQS + RDS)
| Método | Ruta | Auth / Rol | Headers clave | Códigos HTTP | Descripción |
|---|---|---|---|---|---|
| `POST` | `/v2/orders` | `ROLE_BUYER` | `Idempotency-Key` | `201`, `200` (replay), `400`, `401`, `409`, `422` | Crea la orden a partir de una reserva vigente |
| `POST` | `/v2/orders/{orderId}/payments` | `ROLE_BUYER` | `Idempotency-Key` | `202`, `200` (replay), `400`, `401`, `409` | Inicia el pago idempotente y encola procesamiento en SQS |
| `POST` | `/v2/webhooks/payments/{provider}` | Firma HMAC del proveedor | `X-Signature`, `Idempotency-Key` | `200`, `400`, `401` | Recibe confirmación asíncrona de pasarela y dispara `OrderPaid` en EventBridge |
| `GET` | `/v2/orders/{orderId}` | `ROLE_BUYER` (dueño) | — | `200`, `401`, `403`, `404` | Consulta estado de la orden (`PENDING_PAYMENT`, `PAID`, `FAILED`) |

### 3.6 Boletos Digitales (S3 Presigned URLs) y Control de Acceso
| Método | Ruta | Auth / Rol | Códigos HTTP | Descripción |
|---|---|---|---|---|
| `GET` | `/v2/orders/{orderId}/tickets` | `ROLE_BUYER` (dueño) | `200`, `401`, `403`, `404` | Lista los boletos emitidos para la orden |
| `GET` | `/v2/tickets/{ticketId}/download-url` | `ROLE_BUYER` (dueño) | `200`, `401`, `403`, `404`, `409` | Genera una **S3 Presigned URL** temporal (300s) para descargar el QR desde el bucket privado |
| `POST` | `/v2/access/validate` | `ROLE_VALIDATOR` | `200`, `400`, `401`, `403`, `409` | Valida el QR en puerta con semántica *first-scan-wins* dentro del `tenant_id` del validador |

---

## 4. Políticas de Rate Limiting (API Gateway HTTP API)

| Grupo de Rutas | Burst Limit | Rate Limit (req/s) | Estrategia |
|---|---|---|---|
| `GET /v2/catalog/*` | 2,000 | 1,000 | Cacheable en borde (CloudFront) |
| `POST /v2/sessions/*/waiting-room/join` | 5,000 | 2,500 | Protección de flash sale en DynamoDB On-Demand |
| `POST /v2/reservations` | 1,000 | 500 | Protegido además por `X-Queue-Token` y JWT |
| `POST /v2/orders` & `/payments` | 500 | 250 | Protegido por `Idempotency-Key` + buffer SQS |
| `POST /v2/access/validate` | 1,000 | 500 | Baja latencia en puerta |
