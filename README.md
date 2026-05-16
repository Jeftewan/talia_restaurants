# Talia

App web multi-módulo para la gestión integral de restaurantes. Diseñada como SaaS multi-tenant desde el día 1.

## Estructura del monorepo

```
talia/
├── frontend/    Zona del diseñador (Lovable). UI, componentes, vistas.
├── backend/     Zona del backend dev (Claude Code). API, BD, lógica de negocio.
├── SPEC.md      Contrato compartido de entidades y endpoints.
└── .github/
    └── CODEOWNERS
```

## Reglas básicas

- `/frontend` solo lo edita el diseñador (vía Lovable).
- `/backend` solo lo edita el backend dev.
- `SPEC.md` se edita por PR con aprobación de ambos.
- Nadie pushea directo a `main`. Todo va por PR.

Ver `Talia_Metodologia.md` para el detalle del flujo de trabajo.

## Stack

- **Frontend**: React + Vite + TypeScript (generado por Lovable). Apunta a `VITE_API_URL`.
- **Backend**: Node.js + Express + TypeScript + Prisma + PostgreSQL.
- **Hosting backend**: Railway (auto-deploy desde `main`).
- **BD temporal de diseño (solo Entrega 1)**: Supabase.

## Setup local del backend

```bash
cd backend
npm install
cp .env.example .env   # editar con valores reales
npx prisma migrate dev
npm run dev
```
