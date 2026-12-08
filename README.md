# finances-ui (MyFinances)

![MyFinances Project Image](https://github.com/JimcostDev/jimcostdev-images/blob/master/my-finances.webp?raw=true)

Aplicación web para la gestión integral de finanzas personales (**MyFinances**), parte del ecosistema de proyectos de **JimcostDev**. Permite registrar y editar ingresos y gastos por categoría, consultar reportes mensuales con filtros, generar resúmenes anuales y revisar el balance general histórico. Incluye soporte opcional para contribuciones de iglesia (diezmos y ofrendas) configurable por usuario.

## Funcionalidades verificadas

- **Autenticación por sesión (cookies HttpOnly):** registro, inicio y cierre de sesión, y redirección automática según estado de sesión (`/api/auth/*`).
- **Dashboard integrado (`/dashboard`):** navegación lateral responsiva que alterna entre reportes mensuales, creación de reportes, reporte anual, balance general y perfil de usuario.
- **Reportes mensuales:** listado con filtros por año y mes, paginación local, creación, edición y eliminación de reportes con líneas de ingresos y gastos categorizados.
- **Reporte anual y balance general:** consulta de resúmenes financieros agregados (ingreso bruto, ingreso neto, gastos, liquidación y, si aplica, diezmos/ofrendas/iglesia).
- **Gestión de perfil:** consulta, edición de datos personales/contraseña, activación o desactivación de contribuciones de iglesia (`enable_church_contributions`) y eliminación de cuenta con confirmación explícita.
- **PWA básica:** manifiesto en `public/manifest.webmanifest` e iconos en `public/192.png` y `public/512.png`.

## Stack técnico

Versiones declaradas en `package.json`:

- **Framework:** Astro (`^7.4.14`) en modo `output: "server"` con `ClientRouter` (`astro:transitions`)
- **Adaptador de despliegue:** `@astrojs/vercel` (`^12.0.0`)
- **UI interactiva (islas):** React (`^19.0.0`) y React DOM (`^19.0.0`) vía `@astrojs/react` (`^7.1.9`)
- **Estilos:** Tailwind CSS (`^4.0.14`) integrado con `@tailwindcss/vite` (`^4.0.14`)
- **Lenguaje:** TypeScript (`^7.0.2`) extendiendo `astro/tsconfigs/strict`

## Requisitos y scripts

Requiere Node.js y npm.

```bash
# Instalar dependencias
npm install

# Servidor de desarrollo local
npm run dev

# Compilación de producción (SSR / Vercel)
npm run build

# Previsualización local del build
npm run preview

# CLI directa de Astro
npm run astro -- --help
```

## Conexión con el backend (`finances-api`) y entorno

`finances-ui` consume el backend **`finances-api`** (API REST en Go) mediante `fetch` con `credentials: "include"` centralizado en `src/services/http.ts`.

- **Configuración actual de la URL base:** se define en `src/config/apiUrl.ts` (`API_BASE_URL`).
  - Producción (activo por defecto): `https://finances.koyeb.app`
  - Desarrollo local (comentado en el archivo): `http://localhost:3000`
- **Variables de entorno:** actualmente el código fuente no lee variables `PUBLIC_*` desde `.env` (solo usa `import.meta.env.DEV` en `src/components/layout/ErrorBoundary.tsx`). Aunque `.env` y `.env.production` están contemplados en `.gitignore`, el cambio entre entorno local y producción se realiza manualmente en `src/config/apiUrl.ts`.

## Estructura del proyecto

```text
finances-ui/
├── public/                 # Recursos estáticos, logos y manifest.webmanifest
├── src/
│   ├── assets/             # Recursos gráficos internos
│   ├── components/
│   │   ├── auth/           # LoginForm, RegisterForm, SessionRedirect
│   │   ├── dashboard/      # Dashboard, DashboardLayout, ChurchContributionsContext
│   │   ├── layout/         # Header, HeaderNav, ErrorBoundary, FormStickyActions, Title, SectionContainer
│   │   ├── reports/        # ReportsList, Create/Edit/DeleteReportForm, AnnualReport, GeneralBalance, filtros
│   │   └── user/           # UserProfile, EditUserProfileForm, DeleteUserProfile, LoadDataUser
│   ├── config/             # Configuración de URL base del API (apiUrl.ts)
│   ├── interfaces/         # Contratos TypeScript (IAuth, ICategory, IExpense, IIncome, IFinancial, IReport, IUser)
│   ├── layouts/            # Layout principal de Astro (Layout.astro)
│   ├── pages/              # Rutas de Astro (SSR)
│   ├── services/           # Cliente HTTP (http.ts) y servicios por dominio (auth, category, report, user)
│   ├── styles/             # Estilos globales (global.css con @import "tailwindcss")
│   └── utils/              # Utilidades puras (error.ts, passwordStrength.ts)
├── astro.config.mjs        # Configuración de Astro, Vite, alias, React y Vercel
├── tsconfig.json           # Configuración estricta de TypeScript y path aliases
└── package.json            # Dependencias y scripts
```

### Alias configurados

- **Vite (`astro.config.mjs`) y TypeScript (`tsconfig.json`):** `@components`, `@layouts`, `@services`, `@interfaces`
- **TypeScript (`tsconfig.json`):** `@styles/*`, `@utils/*`

## Rutas de la aplicación

- **Públicas:** `/`, `/login`, `/register`, `/404`
- **Protegidas (requieren sesión activa):**
  - `/dashboard` (vista principal con navegación interna)
  - `/reports`, `/create-report`, `/edit-report/[id]`, `/delete-report/[id]`
  - `/annual-report`, `/general-balance`
  - `/edit-profile`, `/delete-user`

## Flujo con agentes de IA

Las convenciones de arquitectura, reglas operativas y skills específicas del repositorio están documentadas en `AGENTS.md` y en la carpeta `skills/`.
