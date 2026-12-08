---
name: astro-react-islands
description: >-
  Arquitectura de páginas Astro SSR (`output: "server"`), islas React 19 (`client:load`),
  layouts, alias y límites de `ErrorBoundary` en `finances-ui`. Usar al crear o modificar
  rutas en `src/pages/`, layouts en `src/layouts/` o componentes de estructura en `src/components/layout/`.
---

# Astro SSR + Islas React 19 en `finances-ui`

## Arquitectura verificada

- **Modo de salida:** `output: "server"` con adaptador `@astrojs/vercel` (`astro.config.mjs`).
- **Transiciones:** `src/layouts/Layout.astro` monta `<ClientRouter />` de `astro:transitions`.
- **Header condicional:** `src/components/layout/Header.astro` se oculta automáticamente en rutas que comienzan con `/dashboard` porque `DashboardLayout.tsx` renderiza su propia barra lateral y cabecera móvil.
- **Islas React:** Las páginas en `src/pages/*.astro` montan componentes React interactivos con `client:load`.

## Reglas clave al modificar páginas y layouts

1. **Enrutamiento:** Usa rutas de archivo de Astro (`src/pages/`). No introduzcas `react-router-dom` aunque figure en `package.json`.
2. **Rutas dinámicas:** Valida `Astro.params.id` en el frontmatter SSR y redirige con `Astro.redirect("/reports")` si falta (ver `src/pages/edit-report/[id].astro` y `src/pages/delete-report/[id].astro`).
3. **Límites de `ErrorBoundary` en Astro:**
   - Un `<ErrorBoundary>` sin directiva `client:*` no hidrata en el cliente.
   - En Astro, un `<ErrorBoundary client:load>` que envuelve otro componente con `client:load` crea islas separadas y **no captura errores de renderizado de la isla hija**. Si necesitas un `ErrorBoundary` real, envuelve el árbol React dentro de un único componente React de entrada.
4. **Alias de importación:**
   - Usa `@components/...`, `@layouts/...`, `@services`, `@interfaces`, `@styles/...`, `@utils/...`.
   - En archivos `.astro` recuerda que `@styles` y `@utils` están en `tsconfig.json`; si agregas un nuevo alias, sincroniza `astro.config.mjs` y `tsconfig.json`.
5. **Estilos Tailwind v4:**
   - Usa sintaxis Tailwind v4 (`bg-linear-to-r`, `bg-linear-to-br`, etc.) consistente con el proyecto.
   - Evita desbordamientos horizontales (`min-w-0 max-w-full overflow-x-hidden`).

## Verificación mínima

```bash
npx tsc --noEmit
ASTRO_TELEMETRY_DISABLED=1 XDG_CONFIG_HOME=/tmp npm run build
```
