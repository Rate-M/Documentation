# Rate&Rated · Registro y gestión de defectos

> **Cambio de nombre:** el proyecto, antes **RateM**, ahora es **Rate&Rated**. Los repositorios conservan el nombre original.

Los defectos se registran en este archivo y como tareas de tipo **Bug** en Jira (clave `RM-#`). Cada defecto sigue el mismo ciclo que una tarea: se corrige en una rama `feature/RM-#-…`, pasa por pull request y, al combinarse, se cierra con la prueba que lo demuestra.

## 1. Niveles de severidad

| Severidad | Criterio | Ejemplo |
|---|---|---|
| Crítica | Impide usar el sistema o expone datos de otras personas | No se puede iniciar sesión; un usuario ve mensajes ajenos |
| Alta | Una función principal no cumple su objetivo | La recuperación de contraseña no llega al usuario |
| Media | Una función falla o es inconsistente, con alternativa | Un filtro no detecta una palabra |
| Baja | Problema menor, de forma o de documentación | Un archivo de dependencias desactualizado |

## 2. Estados

`Abierto` → `En corrección` → `En revisión` (pull request abierto) → `Resuelto` (merge a `main`) → `Cerrado` (verificado con la prueba).

## 3. Registro

| ID | Título | Severidad | Módulo | Estado | Encontrado en |
|---|---|---|---|---|---|
| D-01 | El filtro del frontend no detecta “zorra” | Media | Frontend · moderación | Resuelto | Pruebas RM-108 |
| D-02 | El filtro del frontend no detecta acentos combinados (`cabrón`) | Baja | Frontend · moderación | Resuelto | Pruebas RM-108 |
| D-03 | `package-lock.json` del backend desincronizado: `npm ci` falla | Baja | Backend · dependencias | Resuelto | Preparación del entorno de pruebas |
| D-04 | Los correos no llegan a usuarios reales (cuenta de prueba Ethereal; enlace de recuperación solo en consola) | Alta | Backend · autenticación | Resuelto | Revisión de código para la Unidad 3 |
| D-05 | La ventana de 7 días para calificar y la expiración de reseñas no están implementadas | Media | Frontend y backend · reseñas | Resuelto (expiración por confirmar) | Pruebas RM-103 y RM-105 |
| D-06 | El backend no expone rutas de reseñas ni de confirmación de asistencia; el frontend las simula en modo demo | Alta | Backend · citas y reseñas | Resuelto | Revisión de integración |
| D-07 | El frontend no ofrece eliminar la cuenta, revocar consentimientos ni cerrar sesión desde la interfaz | Media | Frontend · cuenta | Resuelto | Revisión de la Unidad 3 |
| D-08 | El README del frontend es una copia de la documentación y el backend no tiene README ni `.env.example` | Media | Documentación | En corrección | Revisión de la Unidad 3 |
| D-09 | `verificationGuard` no está conectada al router: solo algunas rutas del frontend tienen guardia | Media | Frontend · router | Resuelto | Revisión de la Unidad 3 |

> **Revisión del 4 de diciembre de 2026 (02:50):** el registro se contrastó con `main` de ambos repositorios (Frontend `98c8fe1`, ratem-backend `c2c80dc`). Los defectos D-01 a D-07 y D-09 quedaron resueltos por los cambios integrados; D-08 se resolvió solo en parte. La suite del frontend ya no tiene fallos esperados (252 aprobadas, 4 pendientes).

## 4. Detalle

### D-01 y D-02 · Filtro del frontend con “zorra” y acentos combinados
- **Estado:** resueltos. La suite `modismosMexicanos.spec.ts` ya no marca fallos esperados (`it.fails`) y la ejecución del 04/12 sobre `eab291d` aprueba las 252 pruebas.
- **Historial:** el diccionario del frontend no se normalizaba igual que la palabra escrita (“zorra” → “zora”) y la expresión regular de palabra no incluía marcas combinantes (`\p{M}`), así que “zorra” y “cabrón” con acento separado pasaban sin detectarse. El backend siempre los detectó (`review-moderation.js`).

### D-03 · `package-lock.json` del backend desincronizado
- **Estado:** resuelto. Con `main` (`e59a6a3`), `npm ci` instala las 555 dependencias sin error (verificado el 4 de diciembre de 2026) y el flujo de integración continua lo usa.
- **Historial:** antes, `npm ci` fallaba porque faltaban `@emnapi/core` y `@emnapi/runtime` en el archivo de bloqueo.

### D-04 · Los correos no llegan a usuarios reales
- **Estado:** resuelto. `src/config/mail.js` exige `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS` y `MAIL_FROM` cuando `NODE_ENV=production` y una `CLIENT_URL` con HTTPS; el enlace de recuperación se envía por correo (`sendPasswordResetEmail`, RM-12).
- **Nota:** sin variables SMTP y fuera de producción, el sistema sigue usando una cuenta temporal de Ethereal. Es el comportamiento esperado para desarrollo.
- **Pendiente de evidencia:** una captura del correo de confirmación recibido en un buzón real del dominio.

### D-05 · Ventana de 7 días y expiración de reseñas
- **Historia:** US-26 (calificar dentro de 7 días) y US-27 (publicación y expiración).
- **Estado:** resuelto en la parte de la ventana. `review.service.js` define `REVIEW_WINDOW_MS` (7 días) y responde 409 `REVIEW_WINDOW_CLOSED` cuando el plazo termina.
- **Por confirmar:** qué ocurre con una reseña cuya contraparte nunca califica (expiración). Las pruebas `it.todo` de `RM-103` y `RM-105` siguen como pendientes en el frontend.

### D-06 · Reseñas y asistencia
- **Estado:** resuelto. El backend expone `GET/POST /api/matches/:matchId/invitations/:invitationId/review`, `…/check-ins`, `…/manual-confirmations` y `…/confirmation`. El frontend las consume con `DateCheckin.vue` y `DateReview.vue`, dentro del chat.
- **Nota de comportamiento:** fuera del modo demo, las rutas `/cita/:id/verificar` y `/cita/:id/calificar` redirigen a `/citas`; el flujo real vive en la conversación.
- **Evidencia:** escenario E2E de Playwright «dos personas registran asistencia GPS y publican sus reseñas» (`e2e/ratem.pw.ts`).

### D-07 · Derechos de la persona usuaria sin pantalla
- **Estado:** resuelto. `SettingsView` (`/ajustes`) incluye *Privacidad y ubicación* (revocar la ubicación) y *Eliminar cuenta* (*Solicitar eliminación*, con confirmación). La barra lateral incluye *Cerrar sesión*.
- **Por confirmar:** si la pantalla también permite revocar el consentimiento biométrico (el backend lo admite con `DELETE /api/consents/biometric`).

### D-08 · Documentación de los repositorios
- **Estado:** en corrección. `ratem-backend` ya tiene `README.md` y ambos repositorios tienen `.env.example`. `Frontend/README.md` sigue siendo la copia del documento de diseño, sin instalación ni pruebas.
- **Corrección:** colocar el README entregado en este paquete (instalación, variables de entorno, pruebas, diagramas).

### D-09 · Guardia de navegación incompleta
- **Estado:** resuelto en lo esencial. El router protege con una guardia en línea `Discover`, `ProfileCreate`, `ProfileEdit`, `ProfilePhotos`, `PublicProfile`, `MyProfile`, `Settings`, `Notifications`, `Chats`, `Chat`, `Places`, `DateInvite` y `Dates` (sesión, identidad aprobada y perfil), y `SupportReports` exige rol de moderador o administrador.
- **Nota:** `verificationGuard` (`router/guards.ts`) sigue sin importarse en el router; la protección vive en la guardia en línea. El backend responde 401 o 403 en cualquier caso.

## 5. Plantilla para registrar un defecto nuevo

```
ID: D-##
Título:
Severidad: Crítica | Alta | Media | Baja
Módulo:
Entorno: (rama, navegador, base de datos)
Pasos para reproducir:
1.
2.
Resultado esperado:
Resultado obtenido:
Evidencia: (captura, prueba automatizada o registro)
Jira: RM-#
Estado: Abierto
```

## 6. Seguimiento

Antes de cada Sprint Review se revisa esta tabla: los defectos de severidad Crítica o Alta se atienden en el sprint en curso; los de severidad Media o Baja se priorizan en el Product Backlog. Cada defecto corregido deja una prueba automatizada que evita su regreso.