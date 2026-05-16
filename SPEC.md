# Talia — SPEC

**Contrato compartido entre frontend y backend.** Versión: 0.1 (Entrega 1 — MVP).

Este archivo es la fuente de verdad de qué entidades, campos y endpoints existen. Cualquier cambio se hace por PR con aprobación cruzada.

---

## 1. Convenciones

- **IDs**: `cuid` (string). Generados por el backend (Prisma `@default(cuid())`).
- **Fechas**: ISO-8601 en UTC (`2026-05-16T14:23:00Z`).
- **Dinero**: enteros en la unidad más pequeña (centavos COP). Nunca floats.
- **Naming**: `snake_case` en campos de BD y JSON. `camelCase` solo en TypeScript del cliente si lo decide el front (se mapea en `lib/api.ts`).
- **Multi-tenant**: toda entidad de negocio tiene `restaurant_id` (FK no nullable). El middleware del backend filtra por `restaurant_id` automáticamente.
- **Soft delete**: `deleted_at` nullable en entidades que lo necesiten (productos, mesas). No se borra físicamente.
- **Errores**: el backend devuelve `{ error: { code: string, message: string, details?: object } }` con HTTP status apropiado.

---

## 2. Entidades

### 2.1 Restaurant (tenant)

| Campo | Tipo | Notas |
|---|---|---|
| `id` | string (cuid) | PK |
| `slug` | string | único. Aparece en URL (`/r/{slug}`). |
| `name` | string | nombre comercial |
| `config` | json | configuración libre (timezone, moneda, branding) |
| `plan` | enum `starter \| pro \| enterprise` | default `starter` |
| `created_at` | datetime | |
| `updated_at` | datetime | |

### 2.2 User

| Campo | Tipo | Notas |
|---|---|---|
| `id` | string (cuid) | PK |
| `restaurant_id` | string | FK → Restaurant |
| `email` | string | único dentro del restaurante |
| `password_hash` | string | bcrypt (12 rounds). **Nunca se devuelve en la API.** |
| `name` | string | |
| `role` | enum `admin \| manager \| waiter \| kitchen \| bar \| cashier` | |
| `active` | boolean | default true |
| `created_at` | datetime | |
| `updated_at` | datetime | |

### 2.3 Category

| Campo | Tipo | Notas |
|---|---|---|
| `id` | string (cuid) | PK |
| `restaurant_id` | string | FK |
| `name` | string | "Entradas", "Platos fuertes", "Bebidas" |
| `display_order` | int | orden de aparición en la carta |
| `active` | boolean | default true |

### 2.4 Product

| Campo | Tipo | Notas |
|---|---|---|
| `id` | string (cuid) | PK |
| `restaurant_id` | string | FK |
| `category_id` | string | FK |
| `name` | string | |
| `description` | string? | nullable |
| `price` | int | centavos COP |
| `image_url` | string? | nullable (Entrega 3) |
| `station` | enum `kitchen \| bar` | a qué estación va el pedido |
| `available` | boolean | default true (toggleable en vivo) |
| `deleted_at` | datetime? | soft delete |
| `created_at` | datetime | |
| `updated_at` | datetime | |

### 2.5 Table

| Campo | Tipo | Notas |
|---|---|---|
| `id` | string (cuid) | PK |
| `restaurant_id` | string | FK |
| `label` | string | "Mesa 1", "Barra 3" |
| `qr_token` | string | único. Se usa en URL: `/r/{slug}/m/{qr_token}` |
| `capacity` | int? | opcional |
| `active` | boolean | default true |
| `created_at` | datetime | |

### 2.6 Order

| Campo | Tipo | Notas |
|---|---|---|
| `id` | string (cuid) | PK |
| `restaurant_id` | string | FK |
| `table_id` | string | FK |
| `waiter_id` | string? | FK → User (asignado cuando el mesero aprueba) |
| `status` | enum `draft \| pending_approval \| approved \| in_preparation \| ready \| delivered \| paid \| cancelled` | |
| `subtotal` | int | centavos |
| `tip` | int | centavos, default 0 |
| `total` | int | centavos |
| `notes` | string? | |
| `created_at` | datetime | |
| `updated_at` | datetime | |

### 2.7 OrderItem

| Campo | Tipo | Notas |
|---|---|---|
| `id` | string (cuid) | PK |
| `order_id` | string | FK |
| `product_id` | string | FK |
| `quantity` | int | |
| `unit_price` | int | snapshot del precio al momento del pedido |
| `notes` | string? | "Sin cebolla", "Punto medio" |
| `status` | enum `pending \| in_preparation \| ready \| delivered` | |
| `created_at` | datetime | |

---

## 3. Endpoints (Entrega 1 — MVP)

Base URL: `https://talia.railway.app/api`

Todas las rutas excepto `/auth/*` requieren `Authorization: Bearer <jwt>`. El JWT contiene `user_id`, `restaurant_id`, `role`.

### 3.1 Auth

| Método | Ruta | Descripción |
|---|---|---|
| POST | `/auth/login` | `{ email, password }` → `{ token, refresh_token, user }` |
| POST | `/auth/refresh` | `{ refresh_token }` → `{ token }` |
| POST | `/auth/logout` | invalida el refresh token |
| GET  | `/auth/me` | devuelve el usuario del token |

### 3.2 Restaurant (config del tenant actual)

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/restaurant` | datos del restaurante del token |
| PATCH | `/restaurant` | actualiza `name`, `config` (solo admin) |

### 3.3 Users (admin)

| Método | Ruta | Descripción |
|---|---|---|
| GET    | `/users` | lista usuarios del restaurante |
| POST   | `/users` | crea usuario |
| PATCH  | `/users/:id` | actualiza |
| DELETE | `/users/:id` | desactiva (no borra) |

### 3.4 Categorías y productos

| Método | Ruta | Descripción |
|---|---|---|
| GET    | `/categories` | lista categorías activas |
| POST   | `/categories` | crea (admin/manager) |
| PATCH  | `/categories/:id` | actualiza |
| GET    | `/products` | lista productos. Query: `?category_id`, `?available` |
| POST   | `/products` | crea (admin/manager) |
| PATCH  | `/products/:id` | actualiza |
| DELETE | `/products/:id` | soft delete |

### 3.5 Mesas

| Método | Ruta | Descripción |
|---|---|---|
| GET    | `/tables` | lista mesas |
| POST   | `/tables` | crea (genera `qr_token`) |
| PATCH  | `/tables/:id` | actualiza |
| DELETE | `/tables/:id` | desactiva |

### 3.6 Pedido del cliente (público con qr_token)

| Método | Ruta | Descripción |
|---|---|---|
| GET  | `/public/menu/:slug` | carta pública del restaurante (sin auth) |
| POST | `/public/orders` | `{ slug, qr_token, items: [...] }` → crea Order en `pending_approval` |

### 3.7 Pedidos (staff)

| Método | Ruta | Descripción |
|---|---|---|
| GET   | `/orders` | lista pedidos. Query: `?status`, `?table_id` |
| GET   | `/orders/:id` | detalle |
| POST  | `/orders/:id/approve` | mesero aprueba → `approved` |
| POST  | `/orders/:id/cancel` | cancela |
| PATCH | `/orders/:id/items/:item_id` | cambia status del item (cocina/barra) |
| POST  | `/orders/:id/pay` | marca como pagado |

---

## 4. Estados del pedido

```
draft → pending_approval → approved → in_preparation → ready → delivered → paid
                                                                            ↓
                                                                       cancelled
```

- **draft**: cliente armando pedido (lado del cliente, aún no enviado).
- **pending_approval**: cliente envió, mesero debe aprobar.
- **approved**: mesero confirmó, va a cocina/barra.
- **in_preparation / ready / delivered**: estados por item (cocina y barra los manejan).
- **paid**: cierre del pedido.

---

## 5. Roadmap del SPEC

Este archivo evoluciona por entrega. Cada cambio: PR + review cruzada.

- **0.1 (actual)** — Entrega 1 / MVP: entidades base + endpoints de carta y pedido.
- **0.2** — Entrega 2: división de cuenta, métodos de pago múltiples.
- **0.3** — Entrega 3: inventario, recetas, descuento automático, imágenes.
- **0.4** — Entrega 4: cierre de caja, reportes, métricas.
