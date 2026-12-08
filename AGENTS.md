# AGENTS.md — `finances-ui` (MyFinances)

Guía operativa para agentes de IA que trabajen en el repositorio **`finances-ui`**, frontend web de gestión de finanzas personales (**MyFinances**) dentro del ecosistema **JimcostDev**.

---

## 1. Stack técnico real (verificado)

- **Framework:** Astro (`^7.4.14`, instalado `7.4.14`) en modo SSR (`output: "server"`) con `ClientRouter` (`astro:transitions`).
- **Adaptador de despliegue:** `@astrojs/vercel` (`^12.0.0`).
- **UI interactiva (islas):** React (`^19.0.0`, instalado `19.3.1`) y React DOM (`^19.0.0`) vía `@astrojs/react` (`^7.1.9`).
- **Estilos:** Tailwind CSS (`^4.0.14`, instalado `4.3.5`) con `@tailwindcss/vite` (`^4.0.14`) y `src/styles/global.css` (`@import "tailwindcss";`).
- **Lenguaje:** TypeScript (`^7.0.2`) extendiendo `astro/tsconfigs/strict`.
- **Backend asociado:** `finances-api` (API REST en Go) consumido mediante `fetch` con sesiones por cookie HttpOnly (`credentials: "include"`).

> **Nota sobre dependencias en `package.json`:** `react-router-dom`, `@heroicons/react`, `jwt-decode` y `prop-types` figuran en `package.json`, pero actualmente **no se importan en `src/`**. No introduzcas usos nuevos de esas librerías sin acuerdo explícito ni las elimines fuera del alcance solicitado.

---

## 2. Estructura y alias del repositorio

```text
src/
├── assets/          # Recursos gráficos internos
├── components/
│   ├── auth/        # LoginForm, RegisterForm, SessionRedirect
│   ├── dashboard/   # Dashboard, DashboardLayout, ChurchContributionsContext
│   ├── layout/      # Header.astro, HeaderNav, ErrorBoundary, FormStickyActions, Title, SectionContainer.astro
│   ├── reports/     # ReportsList, Create/Edit/DeleteReportForm, AnnualReport, GeneralBalance, filtros
│   └── user/        # UserProfile, EditUserProfileForm, DeleteUserProfile, LoadDataUser
├── config/          # apiUrl.ts (API_BASE_URL)
├── interfaces/      # Contratos TypeScript (exportados vía src/interfaces/index.ts)
├── layouts/         # Layout.astro (head, SEO, ClientRouter, Header)
├── pages/           # Rutas Astro (SSR)
├── services/        # Cliente HTTP (http.ts) y servicios de dominio (exportados vía src/services/index.ts)
├── styles/          # global.css
└── utils/           # error.ts (getErrorMessage), passwordStrength.ts
```

### Alias configurados

- **Vite (`astro.config.mjs`) y TypeScript (`tsconfig.json`):** `@components`, `@layouts`, `@services`, `@interfaces`.
- **TypeScript (`tsconfig.json`):** `@styles/*`, `@utils/*`.

Usa siempre los alias existentes en lugar de rutas relativas profundas cuando apliquen (`@services`, `@interfaces`, `@components/...`, `@utils/...`).

---

## 3. Convenciones del proyecto

1. **Capa de servicios obligatoria:** Ningún componente debe llamar `fetch` directamente ni construir URLs con `API_BASE_URL`. Toda llamada HTTP pasa por `src/services/http.ts` (`apiJson` / `apiVoid`) y se expone desde `@services`.
2. **Tipado estricto y manejo de errores:**
   - Usa `type` imports (`import type { ... } from "@interfaces"`) para interfaces y tipos.
   - En bloques `catch (err: unknown)` usa `getErrorMessage(err, "...")` de `@utils/error`; evita `any`.
3. **Autenticación y sesión:**
   - La sesión se gestiona exclusivamente mediante cookies HttpOnly del backend (`credentials: "include"`).
   - No guardes JWTs ni credenciales en `localStorage` o `sessionStorage`.
   - Mantén la validación de redirección segura (`getSafeRedirectPath`) en flujos de login.
4. **Contribuciones de iglesia:**
   - Los campos de diezmos, ofrendas e iglesia se muestran u ocultan según `enable_church_contributions` del usuario (vía `useChurchContributions()` en el dashboard o perfil cargado en vistas independientes como `EditReportForm`).
5. **Idioma y UX:**
   - La interfaz de usuario, mensajes de error y documentación del proyecto están en **español**.
   - Mantén el diseño responsivo móvil-primero con Tailwind v4 (`bg-linear-to-*`, `FormStickyActions`, pestañas móviles en formularios largos).
6. **URL del API (`src/config/apiUrl.ts`):**
   - Por defecto apunta a `https://finances.koyeb.app`. Si la cambias temporalmente a `http://localhost:3000` para pruebas locales, asegúrate de no dejar cambios accidentales sin avisar.

---

## 4. Comandos de verificación

- Desarrollo: `npm run dev`
- Build de producción: `npm run build` (en entornos restringidos sin acceso a `~/.config/astro`, usar `ASTRO_TELEMETRY_DISABLED=1 XDG_CONFIG_HOME=/tmp npm run build`)
- Previsualización: `npm run preview`
- Verificación de tipos: `npx tsc --noEmit` (nota: `astro.config.mjs` reporta TS2591 por ausencia de `@types/node`; `src/` debe compilar sin errores)

---

## 5. Reglas operativas para agentes de IA

1. **Investigación vs. implementación:**
   - En modo análisis o diagnóstico, no modifiques archivos de código.
   - En modo implementación, limita los cambios estrictamente al alcance solicitado; no hagas refactorizaciones amplias ni cambios destructivos sin autorización.
2. **Respeto a cambios locales:**
   - Revisa `git status` antes de editar. Nunca reviertas ni sobrescribas cambios previos del usuario sin confirmación explícita.
3. **Prohibido inventar evidencias:**
   - Distingue siempre entre hechos verificados en el código/comandos y suposiciones.
   - No inventes rutas, versiones, variables de entorno, salidas de comandos ni resultados de pruebas que no hayas ejecutado.
4. **Control de versiones (Git):**
   - **Nunca ejecutes `git commit` ni `git push`** salvo instrucción explícita del usuario.
5. **Archivos críticos:**
   - No modifiques `astro.config.mjs`, `tsconfig.json`, `package.json` ni `src/config/apiUrl.ts` salvo que la tarea lo requiera explícitamente.

---

## 6. Uso combinado de `modern-web-guidance` y `skills/` locales

Este repositorio dispone de dos capas de skills complementarias:

1. **`modern-web-guidance` (`.agents/skills/modern-web-guidance/SKILL.md`):**
   - **Cuándo usarla:** al inicio de cualquier tarea de HTML, CSS moderno, formularios, validación, accesibilidad, diálogos/modales, tablas responsivas, animaciones, rendimiento (CWV) o APIs web cliente.
   - **Cómo usarla:** ejecutar `npx -y modern-web-guidance@latest search "<query en inglés>"` y luego `retrieve "<id>"` para validar patrones estándar de la plataforma web antes de escribir soluciones ad-hoc.
   - **Cuándo NO usarla:** tareas puras de configuración de Astro/Vite/TypeScript, contratos de `finances-api` o cambios triviales de texto.
2. **Skills locales del proyecto (`skills/`, registradas vía `.agents/skills.json`):**
   - `astro-react-islands`: arquitectura Astro SSR + islas React 19, layouts, rutas y límites de `ErrorBoundary`.
   - `finances-api-services`: capa `@services`, `@interfaces`, `http.ts` con cookies HttpOnly y manejo de errores.
   - `reports-and-forms`: creación/edición/eliminación/filtrado de reportes, `ChurchContributionsContext`, validaciones y UX móvil.
   - `auth-and-session-flows`: flujos de login, registro, protección de rutas, redirección segura y borrado de cuenta.

**Regla de precedencia:** ante un cambio de UI o funcionalidad en `finances-ui`, consulta primero la **skill local** correspondiente para respetar la arquitectura del repo y combina con **`modern-web-guidance`** para aplicar estándares modernos de HTML/CSS/accesibilidad/formularios sin romper las convenciones locales.
