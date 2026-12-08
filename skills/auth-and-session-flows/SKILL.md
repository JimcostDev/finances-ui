---
name: auth-and-session-flows
description: >-
  Flujos de autenticación por cookie HttpOnly, protección de rutas en `HeaderNav`,
  redirección segura en `LoginForm`, fortaleza de contraseña en `RegisterForm`/`EditUserProfileForm`
  y borrado de cuenta en `DeleteUserProfile`. Usar al tocar autenticación, sesión o perfil de usuario.
---

# Autenticación, sesión y perfil de usuario en `finances-ui`

## Mecanismo de sesión verificado

- **Sin tokens en el cliente:** El backend emite cookies HttpOnly; el frontend verifica sesión llamando `fetchAuthMe()` (`GET /api/auth/me` con `credentials: "include"`).
- **Páginas públicas con redirección:** `/` y `/register` montan `<SessionRedirect client:load />` para enviar al usuario autenticado a `/dashboard`. `LoginForm.tsx` también verifica `fetchAuthMe()` al montar.
- **Protección en cabecera:** `HeaderNav.tsx` define `isProtectedPath(pathname)` y usa `fetchAuthMeWithRetry()` (3 intentos con pausa de 350 ms). Si falla en una ruta protegida, redirige a `/login?redirect=<ruta>`.
- **Dashboard:** `Dashboard.tsx` carga `fetchAuthMe()`, propaga `enable_church_contributions` mediante `ChurchContributionsProvider` y maneja `handleLogout()` llamando `logoutUser()` y redirigiendo a `/`.

## Reglas clave

1. **Mantén la protección contra open redirect:** Conserva `getSafeRedirectPath()` en `LoginForm.tsx` validando `url.origin === window.location.origin` antes de redirigir.
2. **Sincroniza rutas protegidas:** Si agregas una nueva página protegida en `src/pages/`, agrégala a `isProtectedPath()` en `src/components/layout/HeaderNav.tsx` (y verifica si debe ocultarse el header o no en `Header.astro`).
3. **Fortaleza de contraseña:** Reutiliza `computePasswordStrength`, `passwordStrengthBarClass` y `passwordStrengthLabel` de `@utils/passwordStrength` en `RegisterForm` y `EditUserProfileForm`.
4. **Eliminación de cuenta:** Respeta la constante `USER_ACCOUNT_DELETE_CONFIRMATION_PHRASE` (`"eliminar"`) definida en `@interfaces` (`src/interfaces/IUser.ts`).
5. **Estándares de seguridad y formularios:** Consulta `modern-web-guidance` para atributos `autocomplete`, accesibilidad de campos de contraseña y patrones modernos de formularios de autenticación.
