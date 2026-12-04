# Rate&Rated · Principios de seguridad y pruebas de seguridad

> **Cambio de nombre:** el proyecto, antes **RateM**, ahora es **Rate&Rated**. Los repositorios conservan el nombre original.

Este documento resume los controles de seguridad implementados, su relación con OWASP Top 10 y las pruebas que los verifican. Cada afirmación corresponde a código del repositorio `ratem-backend` o `Frontend`, y las limitaciones se declaran en la sección 6.

---

## 1. Autenticación

| Control | Implementación | Archivo |
|---|---|---|
| Correo y contraseña | Registro con `express-validator`: correo válido y normalizado, contraseña de al menos 8 caracteres | `auth.routes.js` |
| Hash de contraseñas | `bcrypt` (nunca se guarda ni se devuelve la contraseña ni `passwordHash`) | `auth.service.js` |
| Token de sesión | JWT firmado con `JWT_SECRET`, con `sub` (id del usuario), `role` y vigencia `JWT_EXPIRES_IN` | `auth.service.js` |
| Confirmación de correo | Token aleatorio de 32 bytes; en la base se guarda su hash SHA-256 con vigencia de 24 h; es de un solo uso | `auth.service.js` |
| Recuperación de contraseña | Token aleatorio de 32 bytes con hash SHA-256 y vigencia de 1 h; responde igual exista o no el correo; el token se invalida al usarse | `auth.service.js` |
| Verificación de identidad | Proveedor externo intercambiable (`KYC_PROVIDER`, por defecto Didit); la mayoría de edad se toma del documento, no de lo declarado | `verification/providers` |
| Consentimientos | Aviso de privacidad y términos versionados (1.0), con fecha de aceptación y revocación | `consents` |

## 2. Autorización y rutas seguras

- **Middleware `authenticate`:** exige `Authorization: Bearer <token>`, valida firma y vigencia, valida que `sub` sea un identificador de 24 caracteres hexadecimales y consulta la cuenta en la base en **cada** petición. Una cuenta eliminada o en proceso de borrado recibe 401 aunque su token no haya vencido.
- **Middleware `requireVerification`:** las rutas de descubrimiento, swipes, matches, avisos, perfil, mensajes, conversaciones, lugares, invitaciones y configuración de la racha solo responden si `verificationStatus` es `approved`; en otro caso devuelve 403 con el código `IDENTITY_VERIFICATION_REQUIRED`. El rol `moderator` no evita esta verificación.
- **Pertenencia al recurso:** el chat, las invitaciones y los avisos comprueban que la persona sea participante del match (`authorizeChat`). Un tercero no puede enviar, leer ni marcar avisos ajenos.
- **Socket.io:** se valida el JWT al conectar, se desconecta al vencer el token y se vuelve a validar la cuenta y el estado del match al reconectar.
- **Frontend:** el router (`router/index.ts`) tiene una guardia que, para `/descubrir`, `/perfil/crear` y `/perfil/editar`, redirige a `/login` si no hay sesión, a `/verificacion` si la identidad no está aprobada y a `/perfil/crear` si falta el perfil; ante un 401 cierra la sesión. La guardia también cubre perfil, fotos, ajustes, avisos, chats, lugares y citas, y `/soporte/reportes` exige rol de moderador o administrador. Existe además `verificationGuard` (`router/guards.ts`, con pruebas), pensada para el resto de las rutas mediante `meta.requiresAuth` y `meta.requiresVerified`, pero **todavía no está conectada al router** (defecto D-09). Mientras tanto, la protección real de los datos recae en el backend, que responde 401 o 403.

Todas las rutas del backend, salvo `register`, `login`, `forgot-password`, `reset-password`, `verify-email`, el webhook del proveedor y `GET /api/health`, pasan por `authenticate`.

## 3. Protección contra ataques comunes (OWASP Top 10)

| Riesgo OWASP | Medida |
|---|---|
| A01 Control de acceso roto | Middleware de autenticación y de verificación, comprobación de pertenencia al match, respuesta 404 para identificadores inválidos, perfiles de cuentas eliminadas ocultos |
| A02 Fallos criptográficos | bcrypt para contraseñas; tokens de un solo uso guardados como hash SHA-256; `helmet` para cabeceras seguras; secretos solo en variables de entorno |
| A03 Inyección | Validación de tipos y formato (`express-validator`, validaciones propias de perfil, `mongoose.isValidObjectId`); los modelos de Mongoose tienen esquemas estrictos; los cursores de paginación se validan antes de consultar |
| A04 Diseño inseguro | Verificación de identidad obligatoria, consentimientos separados, borrado de cuenta en cascada, reseñas que se publican solo cuando ambos califican |
| A05 Configuración incorrecta | `helmet()`, CORS limitado a `CLIENT_URL`, credenciales fuera del repositorio (`.env` ignorado por Git), respuesta 404 uniforme |
| A06 Componentes vulnerables | Dependencias actualizadas (Express 5, Mongoose 9, Jest 30, Vue 3); se recomienda `npm audit` antes de cada versión |
| A07 Fallos de identificación y autenticación | Límite de intentos en inicio de sesión y recuperación (5 por minuto), mismo mensaje ante correo inexistente o contraseña incorrecta, tokens con vigencia |
| A08 Integridad de datos | El webhook del proveedor de identidad se valida con firma **HMAC-SHA256**, comparación en tiempo constante (`timingSafeEqual`) y ventana de tolerancia del sello de tiempo; el servicio de moderación rechaza comentarios de reseñas con lenguaje prohibido (422) |
| A09 Registro y monitoreo | `morgan` registra cada petición en JSON (método, ruta, estado y duración, sin cuerpos, tokens ni correos); los errores 5xx se escriben como JSON con `console.error`; `GET /api/health` permite un monitor externo. No hay alertas ni métricas agregadas (ver `Operacion-y-despliegue.md`) |
| A10 SSRF | El backend solo consulta direcciones fijas (proveedor de identidad y Google Places); el identificador de las fotos de lugares se valida con un patrón |

**Carga de fotos.** `multer` acepta solo JPG o PNG, máximo 5 MB por foto, 6 fotos y 8 campos de texto por solicitud; el borrado usa rutas dentro del directorio de fotos y rechaza cualquier ruta fuera de él.

**Limitación de abuso.** Inicio de sesión, recuperación y solicitud de borrado: 5 intentos por minuto. Chat: 30 envíos por minuto por usuario, aunque use varias conexiones.

**Privacidad.** Los perfiles públicos no incluyen fecha de nacimiento ni datos privados; el serializador oculta la fecha y muestra solo la edad. Revocar la ubicación la borra del perfil.

## 4. Pruebas de seguridad automatizadas

| Qué se verifica | Prueba |
|---|---|
| Credenciales incorrectas dan 401 sin token y con el mismo mensaje | `auth-login.test.js` |
| Correos y tokens vencidos, desconocidos o mal formados se rechazan antes de consultar la base | `auth-register.test.js`, `password-recovery.test.js` |
| Recuperación sin revelar si la cuenta existe | `password-recovery.test.js` |
| Rutas protegidas sin token o con token inválido; cuentas eliminadas pierden acceso | `verification-access.test.js`, `account-deletion.test.js`, `public-profile.test.js` |
| Perfil sin verificar o con rol `moderator` no accede | `verification-access.test.js` |
| Un tercero no lee ni escribe en un chat ajeno; el JWT vencido desconecta | `chat-socket.test.js`, `chat-concurrency-reconnection.test.js` |
| Límite de envío de mensajes; aislamiento entre parejas | `chat-socket.test.js`, `chat-concurrency-reconnection.test.js` |
| Un tercero no puede listar ni marcar avisos ajenos; cursor inválido rechazado | `match-notifications.test.js` |
| No se puede elegir quién envía el *like* ni darse *like* a uno mismo | `mutual-match.test.js` |
| Revocación de consentimientos exige sesión válida | `consent-revocation.test.js` |
| Borrado en cascada y rutas fuera del directorio de fotos | `account-deletion.test.js`, `deletion-cascade.test.js` |
| El perfil público no expone datos privados | `public-profile.test.js`, `discovery.test.js` |
| Filtro de lenguaje ofensivo en reseñas (backend y frontend) | `review-moderation.test.js`, `RM-108-filtro-modismos-mexicanos.spec.ts` |
| Mayoría de edad tomada del documento | `document-age-validation.test.js` |
| Claves de operadores rechazadas, origen ajeno bloqueado y cabeceras de seguridad | `request-security.test.js` |
| Reportes, sanciones y rol de moderación; ocultamiento de reseñas con tres reportes | `moderation.test.js`, `report-sanctions.test.js` |
| Verificación manual por Soporte (plan B de identidad) e invitaciones de un solo uso | `manual-verification.test.js`, `support-invitations.test.js` |
| El botón de invitar queda bloqueado si el umbral no se puede verificar o es inválido | `RM-85-boton-invitar-umbral.spec.ts` |

## 5. Pruebas de seguridad manuales recomendadas

Se ejecutan en el entorno de desarrollo y se registran en [Casos-de-prueba.md](./Pruebas/Casos-de-prueba.md) o como defectos:

1. Llamar a una ruta protegida sin token, con token alterado y con token vencido: debe responder 401.
2. Con una cuenta sin verificar, llamar a `/api/discovery` y `/api/profiles/me`: debe responder 403.
3. Con un usuario ajeno al match, pedir `GET /api/matches/:id/messages` y `…/invitations`: debe rechazarse.
4. Enviar más de 5 intentos de inicio de sesión en un minuto: debe responder 429.
5. Subir un archivo que no sea JPG/PNG y una foto de más de 5 MB: debe rechazarse con 400.
6. Escribir `<script>alert(1)</script>` en el nombre, la biografía y el comentario de una reseña: la interfaz de Vue lo muestra como texto, sin ejecutarlo.
7. Enviar un cuerpo con operadores de MongoDB (`{"email": {"$ne": null}}`) al inicio de sesión: debe rechazarse por validación.
8. Inspeccionar el repositorio con `git log -p -- .env` y buscar secretos: no debe haber ninguno.

## 6. Limitaciones conocidas

- **Rutas del frontend:** la guardia de navegación cubre perfil, descubrimiento, chats, lugares, citas, avisos, ajustes y soporte (D-09 resuelto); el backend es la protección de fondo.
- **MFA:** implementado con TOTP (Google Authenticator). El backend expone `GET /auth/mfa`, `POST /auth/mfa/setup`, `/enable`, `/disable` y `POST /auth/login/totp`, con límite de intentos; al activarlo se invalida la sesión previa y se entregan códigos de recuperación de un solo uso. El frontend lo configura en *Ajustes* (`AuthenticatorSettings.vue`) y lo pide al iniciar sesión. Es opcional por cuenta; la prueba `auth-totp.test.js` cubre el vector RFC 6238, la activación y el rechazo de un código reutilizado. Falta probarlo en producción con un teléfono.
- **Multisesiones:** al ser JWT sin estado, la misma cuenta puede abrir sesión en varios dispositivos a la vez. Los controles actuales son: *cerrar sesión* en el dispositivo, vencimiento del token (`JWT_EXPIRES_IN`), revalidación de la cuenta en cada solicitud (una suspensión o baneo cierra el acceso de inmediato en todos los dispositivos) e invalidación de la sesión previa al activar el autenticador. **No existe** lista de sesiones activas ni cierre remoto de una sesión concreta; para ofrecerlo habría que guardar cada sesión (dispositivo, fecha y token) y exponer una pantalla de gestión.
- **Recuperación de contraseña:** solo por correo electrónico (el enlace vale 1 hora, se usa una sola vez y se envía con SMTP real en producción, D-04 resuelto). El alcance del MVP (historia US-03) definió únicamente este método; pregunta secreta, SMS y llamada **no se implementarán** en esta versión. Los códigos de recuperación del autenticador sirven para entrar sin el teléfono, no para restablecer la contraseña.
- **CSRF:** la API usa tokens en la cabecera `Authorization` (no cookies), por lo que el riesgo de CSRF clásico es bajo. Además, `request-security.test.js` comprueba que se rechaza un origen ajeno en solicitudes que cambian estado; no se probó con una herramienta automática.
- **XSS:** Vue escapa el contenido de las plantillas por defecto y el proyecto no usa `v-html`; no se ejecutó un escáner automático.
- **Tamaño del cuerpo JSON:** `express.json()` usa el límite por defecto de 100 KB.
- **Inyección NoSQL:** `request-security.test.js` comprueba que se rechazan claves de operadores (`$ne`, `$gt`) en el login. Tampoco hay pruebas de penetración.
- **Cobertura:** el backend se prueba contra bases en memoria y mocks.

Comprobación de XSS en el código: `grep -rn "v-html" Frontend/src` no devuelve coincidencias (revisado el 28/11/2026).