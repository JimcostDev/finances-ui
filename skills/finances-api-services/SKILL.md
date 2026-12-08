---
name: finances-api-services
description: >-
  Convenciones para consumir el backend `finances-api` desde `finances-ui` mediante
  `src/services/http.ts`, barrel `@services`, contratos `@interfaces` y manejo seguro de errores.
  Usar al agregar endpoints, ajustar payloads o depurar llamadas HTTP.
---

# Capa de servicios y contratos con `finances-api`

## Principios verificados en el código

- **Punto único de URL:** `src/config/apiUrl.ts` define `API_BASE_URL` (`https://finances.koyeb.app` por defecto; `http://localhost:3000` comentado para local).
- **Cliente HTTP centralizado:** `src/services/http.ts` exporta `apiJson<T>(path, init)` y `apiVoid(path, init)`.
  - Siempre incluye `credentials: "include"` (sesión por cookie HttpOnly).
  - Siempre envía `"Content-Type": "application/json"`.
  - Extrae mensajes de error desde `{ error?: string }` en la respuesta JSON o cae a `Error ${response.status}`.
- **Barrel único para componentes:** Los componentes importan exclusivamente desde `@services` (`src/services/index.ts`) y `@interfaces` (`src/interfaces/index.ts`).

## Mapa de servicios existentes

- `auth.service.ts`: `registerUser`, `loginUser`, `logoutUser`, `fetchAuthMe` (`/api/auth/*`)
- `category.service.ts`: `fetchCategories` (`/api/categories`)
- `report.service.ts`: `fetchReports`, `fetchReportsByMonth`, `createReport`, `updateReport`, `getReportById`, `deleteReport`, `fetchAnnualReport`, `fetchGeneralBalance` (`/api/reports/*`)
- `user.service.ts`: `fetchUserProfile`, `updateUserProfile`, `deleteUserProfile` (`/api/users/profile`)

## Reglas al agregar o modificar endpoints

1. **Nunca llames `fetch` ni importes `API_BASE_URL` en componentes.** Agrega la función en el archivo `*.service.ts` del dominio correspondiente y re-expórtala en `src/services/index.ts`.
2. **Contratos estrictos:** Define o actualiza las interfaces en `src/interfaces/` y expórtalas en `src/interfaces/index.ts` usando `export type`.
3. **Normalización de IDs de MongoDB/Go:** Algunas respuestas del backend Go pueden incluir `id` o `_id` en líneas embebidas (`IIncome`, `IExpense`). Mantén compatibilidad al normalizar líneas en formularios.
4. **Manejo de errores en UI:** En `catch (err: unknown)` usa `getErrorMessage(err, "Mensaje de respaldo en español")` de `@utils/error`.
5. **No modifiques `src/config/apiUrl.ts` en cambios de funcionalidades** salvo solicitud explícita para migrar a variables de entorno.
