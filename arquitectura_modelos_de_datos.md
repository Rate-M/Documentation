# Arquitectura y modelo de datos

> **Proyecto:** Rate&Rated (antes *RateM*; los repositorios conservan los nombres `Rate-M/Frontend`, `Rate-M/ratem-backend` y `Rate-M/Documentation`).
> **Versión analizada:** Frontend `98c8fe1` y `ratem-backend` `c2c80dc` (4 de diciembre de 2026).
> **Producción:** <https://rateandrated.com>

Este documento describe cómo está construido el sistema, cómo se comunican sus partes y qué datos guarda. Todo lo que aparece aquí se contrastó con el código de la rama `main`.

---

## 1. Visión general

Rate&Rated es una aplicación de citas para personas con identidad verificada. El recorrido que valida el MVP es:

1. Registro y aceptación del aviso de privacidad y los términos.
2. Verificación de identidad.
3. Perfil.
4. Descubrimiento y *match*.
5. Chat en tiempo real.
6. Racha de mensajes cumplida.
7. Invitación a un lugar del mapa.
8. Confirmación de la cita por GPS (o manual).
9. Reseñas mutuas publicadas.

### 1.1 Stack tecnológico

| Capa | Tecnología |
|---|---|
| Frontend | Vue 3 (`<script setup>`), Vite, TypeScript, Pinia, vue-router, Vitest, Playwright |
| Backend | Node.js 24, Express 5, Mongoose 9, Socket.io, node-cron, Jest + supertest |
| Base de datos | MongoDB Atlas |
| Identidad | Proveedor de verificación (Didit) o revisión manual por Soporte |
| Mapas y lugares | Google Places (con caché de 30 días) y catálogo comunitario |
| Correo | SMTP (obligatorio en producción) |
| Infraestructura | DigitalOcean (servidor), Cloudflare (dominio y certificados), GitHub Actions (CI/CD) |

### 1.2 Diagrama de componentes

```mermaid
flowchart LR
  subgraph Cliente
    B[Navegador<br/>Vue 3 + Pinia]
  end
  subgraph Cloudflare
    CF[DNS y HTTPS]
  end
  subgraph DigitalOcean
    N[Servidor web<br/>archivos estáticos del frontend]
    A[API Express 5<br/>/api/*]
    S[Socket.io<br/>salas user:id]
    J[node-cron<br/>racha 00:05]
  end
  DB[(MongoDB Atlas)]
  P[Proveedor de<br/>verificación]
  G[Google Places]
  M[SMTP]
  B -->|HTTPS| CF --> N
  CF -->|/api| A
  B <-->|WebSocket| S
  A --> DB
  S --> DB
  J --> DB
  A --> P
  A --> G
  A --> M
```

---

## 2. Backend (`ratem-backend`)

### 2.1 Capas

Cada módulo sigue la misma estructura: **rutas → controlador → servicio → modelo**. Las rutas validan la entrada con `express-validator`, los servicios contienen las reglas de negocio y los modelos de Mongoose definen el esquema.

### 2.2 Módulos

| Módulo (`src/modules/…`) | Responsabilidad |
|---|---|
| `auth` | Registro, login, JWT, recuperación de contraseña, confirmación de correo y MFA con TOTP |
| `users` | Cuenta, bloqueos y solicitud de eliminación |
| `consents` | Consentimientos versionados (privacidad, términos, biometría, ubicación) |
| `verification` | Sesiones de verificación de identidad, evidencias y archivo |
| `profiles` | Perfil, fotos, ubicación y preferencias |
| `discovery` y `swipes` | Descubrimiento de perfiles y *Me gusta* o descartar |
| `matches` y `messages` | Parejas, conversaciones, mensajes y lectura |
| `streaks` | Racha de mensajes y su tarea programada |
| `places` | Lugares de Google, catálogo comunitario y búsqueda de direcciones |
| `dates` | Invitaciones a citas, verificación por GPS y confirmación manual |
| `reviews` | Reseñas mutuas y filtro de lenguaje |
| `moderation` | Reportes, sanciones, panel de Soporte, altas por invitación y revisión manual de identidad |
| `config` | Parámetros públicos del servidor (umbral de racha) |

### 2.3 Middleware global (orden en `app.js`)

1. `helmet` (cabeceras de seguridad).
2. `morgan` en formato JSON (solo fuera de las pruebas).
3. `cors` limitado a `CLIENT_URL` y `FRONTEND_HTTPS_ORIGIN`.
4. `trustedOrigin` en `/api` (rechaza orígenes ajenos en solicitudes que cambian estado).
5. `express.json()`.
6. `rejectOperators` en `/api` (rechaza claves como `$ne` o `$gt`, contra inyección NoSQL).
7. Rutas de cada módulo.
8. Manejador de rutas inexistentes (404) y manejador de errores (400 de validación, 500 sin detalles internos).

### 2.4 Autenticación y control de acceso

- **JWT** en la cabecera `Authorization`. En cada solicitud se **revalida la cuenta** (estado, suspensiones y baneos), de modo que una sanción surte efecto de inmediato.
- `requireVerification` exige identidad aprobada para descubrir, chatear, invitar y reseñar.
- Roles: `user`, `moderator` y `admin`. El panel de Soporte exige moderador o administrador; cambiar roles es solo para administradores.
- **MFA opcional** con TOTP (Google Authenticator) y códigos de recuperación de un solo uso. El secreto se cifra en la base de datos.
- **Límite de intentos** de 5 por minuto en login, MFA y ajustes de seguridad (`express-rate-limit`).

### 2.5 Tiempo real

Socket.io mantiene una sala por persona (`user:<id>`). El cliente envía `message:send` y el servidor entrega `message:new` a la sala de la persona destinataria. Cada mensaje lleva un `clientMessageId` único para evitar duplicados si el cliente reintenta.

### 2.6 Tarea programada de la racha

`node-cron` ejecuta la tarea a las **00:05 (zona horaria America/Mexico_City)**. Es **idempotente**: el modelo `StreakJob` guarda la última fecha procesada, por lo que reiniciar el servidor no duplica el conteo.

### 2.7 Proveedores externos

| Proveedor | Uso | Configuración |
|---|---|---|
| Verificación de identidad | Documento, selfie y comparación; el resultado llega por *webhook* firmado con HMAC | Variable `KYC_PROVIDER` |
| Google Places | Búsqueda y detalle de lugares; los resultados se guardan 30 días | Clave de API en el entorno |
| SMTP | Correos de confirmación y recuperación | `SMTP_*` y `MAIL_FROM` (obligatorias en producción) |

---

## 3. Frontend (`Frontend`)

### 3.1 Estructura

| Carpeta (`src/…`) | Contenido |
|---|---|
| `views/` | Una vista por ruta (login, registro, descubrir, chats, lugares, citas, ajustes, soporte, etc.) |
| `components/` | Componentes reutilizables por dominio (`chat`, `dates`, `places`, `profile`, `layout`, `notifications`) |
| `stores/` | Estado con Pinia: autenticación, chat, citas, verificación, notificaciones |
| `services/` | Cliente HTTP por dominio; cada función recibe el token y llama a `VITE_API_URL` |
| `router/` | Rutas, guardia de navegación y guardias por rol |
| `utils/` | Racha, moderación de lenguaje y utilidades de fecha |
| `legal/` | Aviso de privacidad y términos versionados |
| `__tests__/` | Pruebas de Vitest |
| `e2e/` | Escenarios de Playwright |

### 3.2 Rutas principales

| Ruta | Pantalla | Acceso |
|---|---|---|
| `/` | Página de inicio | Pública |
| `/registro`, `/login`, `/recuperar` | Cuenta y acceso | Pública |
| `/verificacion` | Verificación de identidad | Sesión |
| `/perfil/crear`, `/perfil/editar`, `/perfil/fotos`, `/perfil` | Perfil | Sesión + identidad aprobada |
| `/descubrir` | Descubrir y filtros | Sesión + identidad aprobada |
| `/chats`, `/chat/:id` | Mensajes | Sesión + identidad aprobada |
| `/lugares`, `/cita/nueva`, `/citas` | Lugares y citas | Sesión + identidad aprobada |
| `/notificaciones`, `/ajustes` | Avisos y privacidad | Sesión + identidad aprobada |
| `/soporte/reportes` | Panel de Soporte | Moderador o administrador |
| `/activar-soporte` | Activar una cuenta de Soporte | Enlace de un solo uso |

### 3.3 Modo demostración

Con `VITE_USE_MOCKS=true` la aplicación funciona sin servidor, con conversaciones y citas de ejemplo. En producción se usa `VITE_API_URL=/api` y las pantallas de asistencia y reseña se muestran dentro del chat.

---

## 4. Modelo de datos

La base de datos es MongoDB Atlas, con 17 colecciones.

```mermaid
erDiagram
  USER ||--o| PROFILE : tiene
  USER ||--o{ CONSENT : acepta
  USER ||--o{ VERIFICATION : solicita
  USER ||--o{ SWIPE : emite
  USER ||--o{ BLOCK : bloquea
  USER ||--o{ REPORT : reporta
  MATCH }o--|| USER : userA
  MATCH }o--|| USER : userB
  MATCH ||--o{ MESSAGE : contiene
  MATCH ||--o{ DATE_INVITATION : genera
  DATE_INVITATION ||--o{ DATE_CHECKIN : registra
  DATE_INVITATION ||--o{ REVIEW : recibe
  PLACE ||--o{ DATE_INVITATION : sede
```

### 4.1 Colecciones y campos principales

| Colección | Campos clave | Notas |
|---|---|---|
| `User` | `email`, `passwordHash`, `emailVerified`, `verificationStatus` (pending, approved, rejected), `role`, `mfaEnabled`, `totpSecret` (cifrado), `mfaRecovery`, `deletionRequestedAt` | Los secretos de MFA no se devuelven por defecto (`select: false`) |
| `Profile` | `name`, `birthDate`, `gender`, `interestedIn`, `lookingFor`, `interests`, `zodiacSign`, `bio`, `photos` (1–6), `location` (punto geográfico), `preferences` (`minAge`, `maxAge`, `maxDistanceKm`) | Edad mínima de 18; distancia máxima de 150 km |
| `Consent` | `user`, `type` (privacy, terms, biometric, location), `version`, `acceptedAt`, `revokedAt` | Cada consentimiento se registra por separado |
| `Verification` | `provider`, `providerSessionId`, `documentType`, `evidence`, `supportReview`, `status` (pending, approved, rejected, expired) | La evidencia tiene fecha de expiración |
| `VerificationArchive` | `user`, `evidence`, `expiresAt` | Conserva la evidencia durante su plazo original |
| `Swipe` | `from`, `to`, `action` (like, pass) | Un perfil evaluado no vuelve a aparecer |
| `Match` | `userA`, `userB`, `status` (active, ended), `readBy`, `chatReadThrough`, `streak` (`current`, `lastCountedDate`, `unlockedAt`) | La racha vive dentro del *match* |
| `Message` | `match`, `sender`, `recipient`, `clientMessageId`, `text` (máx. 2000), `reply` | `clientMessageId` evita duplicados |
| `DateInvitation` | `match`, `sender`, `recipient`, `placeId` o `manualPlace`, `coordinates`, `startsAt`, `note` (máx. 300), `proposedBy`, `revision`, `status` (pending, accepted, declined), `manualConfirmedBy`, `confirmedAt`, `confirmationMethod` (location, manual) | Proponer otra hora incrementa `revision` y conserva el estado `pending` |
| `DateCheckin` | `invitation`, `user`, `at`, `distanceMeters`, `accuracyMeters`, `withinRadius` | Se guarda solo el resultado de la comprobación |
| `Review` | `dateEvent`, `match`, `author`, `subject`, `rating` (entero 1–5), `comment`, `status` (hidden, published), `publishedAt` | Se publica cuando ambas personas califican |
| `Place` | `name`, `address`, `hours`, `photos`, `category` (restaurante, café, parque), `location`, `source` (google, community), `status` (pending, approved, rejected, removed) | El catálogo comunitario pasa por revisión |
| `PlaceSearch` | `key`, `placeIds`, `expiresAt` | Caché de 30 días de las búsquedas a Google |
| `Report` | `type` (message, profile, photo, review), `target`, `reporter`, `reportedUser`, `reason`, `priority`, `status`, historial de decisiones | Una reseña con 3 reportes se oculta |
| `Block` | `from`, `to` | Bloqueo entre personas |
| `SupportInvitation` | `email`, `tokenHash`, `invitedBy`, `expiresAt` | Enlace de un solo uso; se elimina al vencer |
| `StreakJob` | `lastProcessedDate` | Garantiza que la tarea diaria sea idempotente |

---

## 5. Reglas de negocio

| Regla | Valor |
|---|---|
| Edad mínima | 18 años, tomada del documento verificado |
| Fotos de perfil | 1 a 6, JPG o PNG, máximo 5 MB cada una |
| Racha | Un día cuenta solo si **ambas personas** escribieron ese día (zona horaria America/Mexico_City) |
| Umbral para invitar | 3 a 5 días de racha, definido por el servidor (`STREAK_THRESHOLD_DAYS`) |
| Invitación a cita | Fecha dentro de los próximos 7 días; nota opcional; el servidor valida la racha mínima |
| Responder invitación | Aceptar, rechazar o proponer otra hora (la hora propuesta debe ser futura) |
| Asistencia por GPS | A menos de **150 m** del lugar y dentro de **30 minutos** de la hora acordada |
| Confirmación manual | La confirman **ambas** personas, con plazo de 24 horas |
| Reseñas | Estrellas de 1 a 5, etiquetas y comentario; ventana de 7 días; se publican cuando ambas califican |
| Filtro de lenguaje | Normaliza leet (`@`, `$`, `0`, `1`, `3`, `4`, `5`, `7`), acentos y letras repetidas |
| Reportes | Una reseña con 3 reportes se oculta; las sanciones son advertencia, vigilancia, suspensión (1 a 30 días) y baneo |
| Recuperación de contraseña | Solo por correo; el enlace vale 1 hora y se usa una sola vez |
| Enlace de confirmación de correo | Válido 24 horas, una sola vez |
| Límite de intentos | 5 por minuto en login, MFA y ajustes de seguridad |
| Catálogo de lugares | Google Places (caché de 30 días) y lugares comunitarios revisados por Soporte |

---

## 6. Decisiones de diseño relevantes

- **La racha es del servidor.** El cliente solo la muestra; la tarea de las 00:05 es la fuente de verdad. Así no se puede alterar desde el navegador.
- **La asistencia vive en el chat.** En producción la verificación por GPS y la reseña se hacen desde la tarjeta de la cita; las rutas `/cita/:id/verificar` y `/cita/:id/calificar` solo se usan en el modo demostración.
- **No se guarda la ubicación en bruto de la cita.** `DateCheckin` conserva la distancia, la precisión y si estuvo dentro del radio.
- **Revalidación por solicitud.** Una sanción o un cambio de estado de la cuenta se aplica de inmediato, sin esperar a que el token venza.
- **Identidad con plan B.** Si el proveedor automático falla, Soporte puede revisar la evidencia manualmente.