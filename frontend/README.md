# Frontend (Talia)

**Zona exclusiva del diseñador (Lovable).** El backend dev no toca esta carpeta.

Lovable se conecta a este repo y trabaja sobre `/frontend`. Todo lo que genere se commitea aquí automáticamente.

## Variables de entorno (Lovable → Settings → Environment)

| Variable | Entrega | Valor |
|---|---|---|
| `VITE_SUPABASE_URL` | Solo E1 | URL del proyecto Supabase `talia-mvp` |
| `VITE_SUPABASE_ANON_KEY` | Solo E1 | anon/public key (NUNCA service_role) |
| `VITE_API_URL` | E1+ | `https://talia.railway.app/api` |
| `VITE_APP_ENV` | Todas | `development` \| `production` |

## Reglas

- No tocar `/backend` ni `SPEC.md` directamente. Para nuevos campos: PR a `SPEC.md` primero.
- Solo consumir la API documentada en `SPEC.md`.
- En Entrega 1 se puede usar el cliente de Supabase. A partir de Entrega 2, todo va contra `VITE_API_URL`.
