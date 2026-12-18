# MV-47: Deploy a producción

**Responsable:** Brandon Alejandro Pedraza Valdez  
**Sprint:** 6  
**Estado:** Completado  

---

## 1. Arquitectura desplegada

La tarea original planteaba *"Frontend en Vercel, backend y BD en Railway/Render"*. Durante el proyecto la arquitectura quedó como un **monolito Next.js**: el backend son las rutas `src/app/api/**` y los Server Actions, que se ejecutan como funciones serverless dentro del mismo deploy de Vercel. Por eso no existe un servicio de backend separado que subir a Railway/Render, y la base de datos vive en Supabase.

| Capa | Proveedor | Detalle |
|------|-----------|---------|
| Frontend (SSR + estáticos) | **Vercel** | Proyecto `maestro-virtual/maestro-virtual`, Next.js 16 |
| Backend (API Routes / Server Actions) | **Vercel Functions** | Región `iad1` (Washington D.C.), la misma zona que la BD |
| Base de datos | **Supabase PostgreSQL** | `aws-0-us-east-1`, pooler en modo transacción (puerto `6543`) para la app |
| Storage de imágenes | **Supabase Storage** | Bucket público `events` (portadas de cursos/eventos y patrocinadores) |
| Correo | **Resend** / Gmail API | Remitentes con dominio `maestrovirtual.org` verificado |

## 2. Flujo de despliegue

El deploy está conectado por la **integración Git de Vercel** con el repositorio `maestrovirtual/Maestro-virtual`:

| Evento | Resultado |
|--------|-----------|
| Merge a `main` | Deploy de **Production** en `https://www.maestrovirtual.org` |
| Push / PR a cualquier otra rama (`develop`, `feature/*`, …) | Deploy de **Preview** con URL propia, reportado como check en el PR |

GitHub Actions (`.github/workflows/ci.yml` y `playwright.yml`) corre lint, pruebas unitarias, build y E2E en cada push/PR, pero **no** despliega: el deploy lo hace únicamente Vercel.

### 2.1. Migraciones de base de datos

Vercel **no** aplica migraciones automáticamente (el script `build` solo ejecuta `next build`). Cuando un PR incluye archivos nuevos en `prisma/migrations/`, hay que aplicarlos contra la base de producción **antes** de mergear a `main`:

```bash
# Con DIRECT_URL apuntando a la conexión directa (puerto 5432) de producción
npx prisma migrate deploy
```

`prisma.config.ts` usa `DIRECT_URL` para el CLI porque el pooler en modo transacción no soporta los advisory locks de las migraciones.

## 3. Variables de entorno en Vercel

Se configuran en *Vercel → Project → Settings → Environment Variables* (entorno **Production**). La referencia completa está en `.env.example`; las críticas para producción son:

| Variable | Valor en producción |
|----------|---------------------|
| `NEXT_PUBLIC_APP_URL` | `https://www.maestrovirtual.org` (enlaces de recuperación de contraseña) |
| `NEXT_PUBLIC_SITE_URL` | `https://www.maestrovirtual.org` (la página de detalle de curso consulta `/api/courses`; sin esta variable cae a `localhost` y muestra los datos mock) |
| `DATABASE_URL` | Pooler de Supabase, puerto `6543`, `?pgbouncer=true` |
| `DIRECT_URL` | Conexión directa de Supabase, puerto `5432` |
| `AUTH_SECRET` | Secreto de 32+ caracteres para sesiones |
| `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, `SUPABASE_STORAGE_BUCKET` | Proyecto de Supabase |
| `RESEND_API_KEY`, `MAIL_FROM`, `MAIL_FROM_NOTIFICATIONS`, `CONTACT_EMAIL` | Correo transaccional |
| `GMAIL_OAUTH_REDIRECT_URI` | `https://www.maestrovirtual.org/api/admin/mailbox/gmail/callback` (también debe estar autorizada en Google Cloud) |

> [!IMPORTANT]
> Las variables `NEXT_PUBLIC_*` se incrustan en el bundle durante el build: después de cambiarlas en Vercel hay que hacer **Redeploy** para que tomen efecto.

## 4. Verificación (18/12/2026)

| Prueba | Resultado |
|--------|-----------|
| Último deploy de Production | Commit `8cde97e` (HEAD de `main`, PR #71), estado `success` en Vercel |
| `GET https://www.maestrovirtual.org/es` | `200`, `server: Vercel` |
| `GET /api/courses` | `200`, 10 cursos desde Supabase |
| `GET /api/events` | `200`, eventos desde Supabase |
| `GET /es/courses/seguridad-linea` (curso que solo existe en BD) | `200`, renderiza datos reales (no mock) |

Comandos para repetir la verificación:

```bash
curl -sI https://www.maestrovirtual.org/es | head -5
curl -s https://www.maestrovirtual.org/api/courses | head -c 300
gh api repos/maestrovirtual/Maestro-virtual/deployments --jq '.[] | select(.environment=="Production") | .sha' | head -1
```

## 5. Rollback

Si un deploy de producción falla: *Vercel → Deployments*, elegir el último deploy sano y usar **Promote to Production** (o **Instant Rollback**). No requiere revertir commits; después se corrige en una rama y se vuelve a mergear a `main`. Si el problema fue una migración, revertirla requiere una migración nueva: Prisma no tiene `migrate down`.
