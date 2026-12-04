# Referencia de la API

> **Proyecto:** Rate&Rated · **Base:** `https://rateandrated.com/api` (en local, `http://localhost:3000/api`)
> **Versión analizada:** `ratem-backend` `c2c80dc` (4 de diciembre de 2026). Rutas tomadas de `src/modules/*/*.routes.js`.

## 1. Convenciones

| Tema | Detalle |
|---|---|
| Formato | JSON (`Content-Type: application/json`); las fotos se envían como `multipart/form-data` |
| Autenticación | Cabecera `Authorization: Bearer <JWT>` |
| Identidad verificada | Las rutas marcadas con ✔ exigen que la cuenta tenga la identidad aprobada |
| Roles | `user`, `moderator`, `admin` |
| Límite de intentos | 5 por minuto en login, MFA y ajustes de seguridad (responde 429) |
| Orígenes | Las solicitudes que cambian estado desde un origen ajeno se rechazan |
| Entrada | Las claves que empiezan con `$` se rechazan (protección contra inyección NoSQL) |

### 1.1 Códigos de respuesta

| Código | Significado |
|---|---|
| 200 / 201 | Operación correcta |
| 400 | Datos inválidos (el cuerpo trae el detalle por campo) |
| 401 | Falta el token, está vencido o la cuenta no existe |
| 403 | Cuenta sin identidad aprobada, suspendida o sin el rol necesario |
| 404 | Recurso inexistente |
| 409 | Conflicto de estado (por ejemplo, ventana de reseña cerrada) |
| 429 | Demasiados intentos |
| 500 | Error interno (sin detalles internos en la respuesta) |

---

## 2. Salud

| Método | Ruta | Acceso | Descripción |
|---|---|---|---|
| GET | `/health` | Pública | Devuelve `{"status":"ok"}`; la usa el despliegue para verificar la versión nueva |

## 3. Autenticación (`/auth`)

| Método | Ruta | Acceso | Descripción |
|---|---|---|---|
| POST | `/auth/register` | Pública | Crea la cuenta (correo, contraseña de 8 o más caracteres, aceptación de privacidad y términos) y envía el correo de confirmación |
| GET | `/auth/verify-email` | Pública | Confirma el correo con el enlace de un solo uso (24 h) |
| POST | `/auth/login` | Pública | Devuelve el JWT; si la cuenta tiene MFA, responde 202 con un reto (vigente 5 minutos) para el segundo paso |
| POST | `/auth/login/totp` | Pública (limitada) | Completa el inicio de sesión con el código de Google Authenticator o uno de recuperación |
| POST | `/auth/forgot-password` | Pública | Envía el enlace de recuperación (1 h); responde igual si el correo no existe |
| POST | `/auth/reset-password` | Pública | Cambia la contraseña con el enlace |
| GET | `/auth/verification-status` | Sesión | Estado de la verificación de identidad |
| GET | `/auth/mfa` | Sesión | Indica si el MFA está activo |
| POST | `/auth/mfa/setup` | Sesión (limitada) | Genera el secreto y el código QR |
| POST | `/auth/mfa/enable` | Sesión (limitada) | Activa el MFA y entrega los códigos de recuperación (se muestran una sola vez) |
| POST | `/auth/mfa/disable` | Sesión (limitada) | Desactiva el MFA con un código de la app o de recuperación |
| POST | `/auth/support-invitations/accept` | Pública (limitada) | Activa una cuenta de Soporte con el enlace de invitación |

## 4. Cuenta y privacidad

| Método | Ruta | Acceso | Descripción |
|---|---|---|---|
| GET | `/consents/me` | Sesión | Consentimientos vigentes |
| POST | `/consents/:type` | Sesión | Acepta un consentimiento (`privacy`, `terms`, `biometric`, `location`) |
| DELETE | `/consents/:type` | Sesión | Revoca un consentimiento (la ubicación se borra y el descubrimiento se bloquea) |
| POST | `/users/me/deletion-requests` | Sesión (limitada) | Solicita la eliminación de la cuenta y de sus datos |
| GET | `/users/me/blocks` | Sesión | Lista de bloqueos |
| PUT | `/users/me/blocks/:id` | Sesión | Bloquea a una persona |
| DELETE | `/users/me/blocks/:id` | Sesión | Quita el bloqueo |

## 5. Verificación de identidad (`/verification`)

| Método | Ruta | Acceso | Descripción |
|---|---|---|---|
| POST | `/verification/sessions` | Sesión | Crea una sesión con el proveedor de verificación |
| GET | `/verification/sessions/current` | Sesión | Estado de la sesión actual |

## 6. Perfil (`/profiles`) ✔

| Método | Ruta | Descripción |
|---|---|---|
| POST | `/profiles/me` | Crea el perfil (de 1 a 6 fotos, JPG o PNG, máximo 5 MB) |
| GET | `/profiles/me` | Mi perfil |
| PATCH | `/profiles/me` | Edita mis datos |
| PUT | `/profiles/me/photos` | Reemplaza las fotos |
| PUT | `/profiles/me/location` | Guarda mi ubicación aproximada |
| DELETE | `/profiles/me/location` | Borra mi ubicación |
| PATCH | `/profiles/me/preferences` | Edad mínima y máxima y distancia máxima (1 a 150 km) |
| GET | `/profiles/:id` | Perfil público, con calificación promedio y reseñas publicadas |

## 7. Descubrimiento y *match*

| Método | Ruta | Acceso | Descripción |
|---|---|---|---|
| GET | `/discovery` | ✔ | Perfiles que cumplen mis preferencias y el interés mutuo, sin repetir los ya evaluados |
| POST | `/swipes` | ✔ | Registra *Me gusta* o descartar; si hay reciprocidad, crea el *match* y avisa a ambas personas |
| GET | `/matches` | Sesión | Mis parejas activas |
| DELETE | `/matches/:id` | Sesión | Deshace el *match* para ambas personas |

## 8. Chat y avisos

| Método | Ruta | Acceso | Descripción |
|---|---|---|---|
| GET | `/conversations` | ✔ | Lista de conversaciones con vista previa, hora, mensajes sin leer y estado en línea |
| GET | `/matches/:id/messages` | ✔ | Historial de una conversación |
| GET | `/notifications` | Sesión | Avisos (nuevos *matches*, respuestas, reseñas) |
| PATCH | `/notifications/:id/read` | Sesión | Marca un aviso como leído |
| GET | `/config/streak` | ✔ | Umbral de racha vigente (3 a 5 días) |

**Eventos de Socket.io** (sala `user:<id>`)

| Evento | Dirección | Contenido |
|---|---|---|
| `message:send` | Cliente → servidor | Texto (máximo 2000 caracteres) y `clientMessageId` único |
| `message:new` | Servidor → cliente | Mensaje entregado a la persona destinataria |

## 9. Lugares (`/places`) ✔

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/places` | Lugares cercanos o por búsqueda (Google Places con caché de 30 días y catálogo comunitario) |
| POST | `/places/address-search` | Busca una dirección para colocar un marcador |
| POST | `/places/proposals` | Propone un lugar para el catálogo comunitario |
| GET | `/places/community` | Lugares comunitarios aprobados |
| GET | `/places/community/catalog` | Catálogo comunitario completo |
| GET | `/places/community/:id` | Detalle de un lugar comunitario |
| GET | `/places/community/:id/photos/:filename` | Foto de un lugar comunitario |
| GET | `/places/:placeId` | Detalle de un lugar de Google |

## 10. Citas, asistencia y reseñas (`/matches/:matchId/invitations`) ✔

| Método | Ruta | Descripción |
|---|---|---|
| POST | `/matches/:matchId/invitations` | Envía la invitación (lugar, fecha dentro de 7 días, nota); el servidor valida la racha mínima |
| GET | `/matches/:matchId/invitations` | Invitaciones de la pareja |
| PATCH | `/matches/:matchId/invitations/:invitationId` | Aceptar, rechazar o proponer otra hora (la hora debe ser futura) |
| POST | `/matches/:matchId/invitations/:invitationId/check-ins` | Verificación por GPS: a menos de 150 m y dentro de 30 minutos de la hora acordada |
| POST | `/matches/:matchId/invitations/:invitationId/manual-confirmations` | Confirmación manual de una persona; la cita se confirma cuando ambas lo hacen (24 h) |
| GET | `/matches/:matchId/invitations/:invitationId/confirmation` | Estado de la confirmación |
| GET | `/matches/:matchId/invitations/:invitationId/review` | Estado de la reseña de esta cita para mí y para la otra persona |
| POST | `/matches/:matchId/invitations/:invitationId/review` | Envía la reseña (1 a 5 estrellas, etiquetas, comentario); responde 409 `REVIEW_WINDOW_CLOSED` si pasaron 7 días |

## 11. Reportes y moderación

| Método | Ruta | Acceso | Descripción |
|---|---|---|---|
| POST | `/reports` | ✔ | Reporta un mensaje, perfil, foto o reseña |
| GET | `/moderation/reports` | Moderador o administrador | Cola de reportes con prioridad |
| GET | `/moderation/reports/:id` | Moderador o administrador | Detalle de un reporte |
| PATCH | `/moderation/reports/:id` | Moderador o administrador | Cambia el estado (en revisión o resuelto) con nota |
| POST | `/moderation/reports/:id/sanction` | Moderador o administrador | Advertencia, vigilancia, suspensión (1 a 30 días) o baneo |
| GET | `/moderation/users` | Moderador o administrador | Cuentas |
| PATCH | `/moderation/users/:id/status` | Moderador o administrador | Cambia el estado de una cuenta |
| PATCH | `/moderation/users/:id/role` | Administrador | Cambia el rol |
| GET | `/moderation/places` | Moderador o administrador | Lugares pendientes |
| POST | `/moderation/places` | Moderador o administrador | Publica un lugar (con fotos) |
| PATCH | `/moderation/places/:id` | Moderador o administrador | Aprueba, rechaza o retira un lugar |
| POST | `/moderation/places/address-search` | Moderador o administrador | Busca una dirección para colocar el marcador |
| POST | `/moderation/places/:id/photos` | Moderador o administrador | Agrega fotos a un lugar |
| GET | `/moderation/verifications` | Moderador o administrador | Solicitudes de identidad para revisión manual |
| GET | `/moderation/verifications/:id/evidence/:slot` | Moderador o administrador | Evidencia de una solicitud |
| PATCH | `/moderation/verifications/:id/review` | Moderador o administrador | Aprueba o rechaza la identidad |
| POST | `/moderation/support-invitations` | Con permiso de invitar | Invita a una persona al equipo de Soporte |
| GET | `/moderation/activity` | Moderador o administrador | Actividad reciente de Soporte |

---

## 12. Ejemplo: iniciar sesión con MFA

```http
POST /api/auth/login
{ "email": "ana@correo.com", "password": "********" }
→ 202 { "mfaRequired": true, "challenge": "…" }   (el reto vale 5 minutos)

POST /api/auth/login/totp
{ "challenge": "…", "code": "123456" }
→ 200 { "token": "<JWT>", "user": { … } }
```

> Los campos de cada cuerpo están definidos con `express-validator` en el archivo de rutas de cada módulo; el ejemplo de arriba se tomó de `auth.controller.js` y `mfa.service.js`.