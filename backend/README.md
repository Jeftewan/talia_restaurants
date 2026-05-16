# Backend (Talia)

**Zona exclusiva del backend dev.** El diseñador no toca esta carpeta.

## Stack

- Node.js 20+ · TypeScript · Express
- Prisma + PostgreSQL
- JWT propio (acceso + refresh), bcrypt para passwords
- Multi-tenant: `restaurant_id` en toda entidad, middleware lo filtra por JWT

## Setup local

```bash
npm install
cp .env.example .env   # editar DATABASE_URL y JWT_SECRET
npx prisma migrate dev --name init
npm run dev
```

Health check: `GET http://localhost:3000/api/health`

## Deploy (Railway)

Auto-deploy desde `main`. Variables de entorno se configuran en la UI de Railway (no en código). Ver `Talia_Metodologia.md` §8.2.

`npm run build` → `npm start` (Railway las ejecuta).

## Estructura prevista

```
backend/
├── src/
│   ├── index.ts            entry point
│   ├── routes/             rutas por módulo (auth, orders, products, ...)
│   ├── middleware/         auth, tenant (inyecta restaurant_id), validación
│   ├── services/           lógica de negocio
│   └── lib/                prisma client, jwt, hash
├── prisma/
│   └── schema.prisma       multi-tenant
└── .env                    NUNCA al repo
```

## Reglas

- Ningún endpoint accede a datos sin pasar por el middleware de tenant.
- Cualquier nuevo campo/endpoint empieza en `SPEC.md` (PR con review del diseñador).
- Pagos, estados de pedido, inventario: lógica acá, nunca en el frontend.
