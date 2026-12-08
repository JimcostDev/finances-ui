---
name: reports-and-forms
description: >-
  Patrones para vistas y formularios de reportes financieros (`ReportsList`, `CreateReportForm`,
  `EditReportForm`, `DeleteReportForm`, `AnnualReport`, `GeneralBalance`), filtros,
  contribuciones de iglesia (`ChurchContributionsContext`) y acciones fijas (`FormStickyActions`).
  Usar al modificar lógica financiera, formularios o filtros de reportes.
---

# Reportes financieros y formularios en `finances-ui`

## Componentes y lógica existente

- **Listado y filtros:** `ReportsList.tsx`, `ReportsFiltersBar.tsx`, `ReportsFilteredEmpty.tsx` y el hook `useReportsFilters.ts` (orden cronológico por `year * 12 + monthIndex`, filtros por año/mes, atajo "Este mes", paginación local de 6 elementos por página).
- **Creación y edición:** `CreateReportForm.tsx` (512 líneas) y `EditReportForm.tsx` (605 líneas).
  - Montos en el estado del formulario se manejan como `string` (`ICreateReportLineForm` / `IReportLineForm`) y se convierten a `number` en `IReportPayload` al enviar.
  - En `EditReportForm.tsx` se valida el formato ObjectId de MongoDB (`/^[0-9a-fA-F]{24}$/`) antes de consultar `getReportById`.
  - En móvil usan pestañas (`mobilePanel: "ingresos" | "gastos"`) y en escritorio (`lg`) muestran ambas secciones, con `FormStickyActions` para guardar/cancelar.
- **Resúmenes agregados:** `AnnualReport.tsx` y `GeneralBalance.tsx` consumen `IFinancialSummary`.

## Reglas clave

1. **Contribuciones de iglesia (`enable_church_contributions`):**
   - Dentro del dashboard, lee el estado con `useChurchContributions()` (`ChurchContributionsContext`).
   - En vistas fuera del dashboard (como `/edit-report/[id]`), carga el perfil con `fetchUserProfile()` para determinar si mostrar el campo de porcentaje de ofrenda y totales de diezmos/ofrendas/iglesia.
   - Respeta la escala del porcentaje de ofrenda en la UI (`0–100`) y su conversión al payload esperado por `finances-api`.
2. **Estándares web modernos:**
   - Antes de cambiar validación de formularios, controles accesibles, diálogos de confirmación o tablas responsivas, consulta `modern-web-guidance` (`search` + `retrieve`).
3. **Componentes compartidos de UI:**
   - Reutiliza `Title` (`@components/layout/Title.tsx`) y `FormStickyActions` (`@components/layout/FormStickyActions.tsx`) para mantener consistencia visual.
4. **Cuidado con efectos y desmontaje:**
   - Usa bandera `let cancelled = false` con cleanup en `useEffect` al hacer peticiones asíncronas (como en `AnnualReport.tsx` y `LoginForm.tsx`).
5. **Alcance acotado:**
   - `CreateReportForm.tsx` y `EditReportForm.tsx` son extensos; evita refactorizarlos por completo salvo que la tarea pida extraer subcomponentes o hooks compartidos.
