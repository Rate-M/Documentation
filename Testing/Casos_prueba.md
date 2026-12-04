# Rate&Rated · Casos de prueba

> **Cambio de nombre:** el proyecto, antes **RateM**, ahora es **Rate&Rated**. Los repositorios conservan el nombre original.

Cada caso tiene identificador, descripción, precondiciones, pasos, resultado esperado, resultado obtenido y estado. La columna **Automatización** indica el archivo de prueba que lo ejecuta; el caso es repetible con `npm test` (backend) o `npx vitest run` (frontend).

**Estados:** *Aprobado* (ejecutado el 28/11/2026 y coincide con lo esperado) · *Por confirmar* (el archivo usa `mongodb-memory-server`, que no pudo descargar su binario en el entorno aislado; debe ejecutarse en una máquina del equipo) · *Defecto conocido* (ver [Registro-de-defectos.md](./Registro-de-defectos.md)) · *Pendiente* (función aún no implementada).

> **Revisión del 04/12/2026:** se volvió a ejecutar la suite sobre `main` (frontend: 249 pruebas aprobadas; backend: 239 aprobadas, 12 archivos *Por confirmar* por la descarga del binario de MongoDB). Los casos de asistencia y reseñas (`CP-CIT-06`, `CP-CIT-07`, `CP-RES-*`) ya cuentan con rutas reales en el backend y con un escenario E2E de Playwright.

Rutas de las pruebas: `B:` = `ratem-backend/tests/`, `F:` = `Frontend/src/__tests__/`.

---

## 1. Autenticación y cuenta

| ID | Descripción | Precondiciones | Pasos | Resultado esperado | Automatización | Resultado obtenido | Estado |
|---|---|---|---|---|---|---|---|
| CP-AUT-01 | Registro y confirmación de correo una sola vez | Correo no registrado | 1. `POST /api/auth/register` con correo, contraseña y aceptaciones<br>2. Abrir el enlace `GET /api/auth/verify-email?token=…`<br>3. Repetir el mismo enlace | 201 al registrar sin exponer `passwordHash`; contraseña guardada con bcrypt; token guardado como hash SHA-256 con vigencia de 24 h; 200 al confirmar; 400 al reutilizar el enlace | `B:auth-register.test.js` | Coincide | Aprobado |
| CP-AUT-02 | Rechazo de correo duplicado | Existe un usuario con ese correo | Registrar de nuevo el mismo correo | Error 409; no se crea usuario, consentimiento ni correo | `B:auth-register.test.js` | Coincide | Aprobado |
| CP-AUT-03 | Registro sin aceptar privacidad o términos | — | Registrar con `acceptPrivacy` o `acceptTerms` en `false` | Error 400; no se crea el usuario | `B:auth-register.test.js` | Coincide | Aprobado |
| CP-AUT-04 | Enlace de confirmación vencido o desconocido | Token vencido o inexistente | Abrir `verify-email` con ese token | 400; el correo sigue sin confirmarse | `B:auth-register.test.js` | Coincide | Aprobado |
| CP-AUT-05 | Inicio de sesión correcto | Usuario registrado | `POST /api/auth/login` con credenciales válidas | 200 con un JWT válido | `B:auth-login.test.js` | Coincide | Aprobado |
| CP-AUT-06 | Contraseña incorrecta o correo inexistente | — | Iniciar sesión con credenciales inválidas | 401 sin token y con el mismo mensaje en ambos casos (no revela si el correo existe) | `B:auth-login.test.js` | Coincide | Aprobado |
| CP-AUT-07 | Recuperar contraseña | Usuario registrado | 1. `POST /api/auth/forgot-password`<br>2. `POST /api/auth/reset-password` con el token<br>3. Iniciar sesión con la nueva contraseña | Solo la nueva contraseña permite entrar; el token queda invalidado | `B:password-recovery.test.js` | Coincide | Aprobado |
| CP-AUT-08 | Token de recuperación vencido o desconocido | — | Enviar `reset-password` con ese token | 400; la contraseña no cambia | `B:password-recovery.test.js` | Coincide | Aprobado |
| CP-AUT-09 | Recuperación con correo inexistente | — | `forgot-password` con un correo no registrado | Respuesta genérica, sin revelar si la cuenta existe | `B:password-recovery.test.js` | Coincide | Aprobado |
| CP-AUT-10 | Solicitud de eliminación de cuenta | Sesión iniciada | `POST /api/users/me/deletion-requests` con la contraseña | Cuenta marcada para borrado; el JWT deja de funcionar; no puede volver a iniciar sesión; se revocan enlaces de recuperación | `B:account-deletion.test.js` | Coincide | Aprobado |
| CP-AUT-11 | Eliminación con contraseña incorrecta o sin sesión | — | Solicitar el borrado con contraseña errónea o sin token | Rechazada; la cuenta no cambia | `B:account-deletion.test.js` | Coincide | Aprobado |
| CP-AUT-12 | Borrado en cascada | Cuenta con solicitud de borrado | Ejecutar `npm run deletions:process` | Se eliminan fotos, perfil, consentimientos, sesiones, swipes, mensajes, matches y usuario; no se afectan otras cuentas; un archivo ausente no interrumpe el proceso | `B:deletion-cascade.test.js` | Coincide | Aprobado |

## 2. Verificación de identidad, perfil y privacidad

| ID | Descripción | Precondiciones | Pasos | Resultado esperado | Automatización | Resultado obtenido | Estado |
|---|---|---|---|---|---|---|---|
| CP-VER-01 | Bloqueo de rutas sin identidad aprobada | Usuario con estado `pending`, `rejected` o sin estado | Llamar a `/api/profiles/me` | Acceso denegado | `B:verification-access.test.js` | Coincide | Aprobado |
| CP-VER-02 | Acceso con identidad aprobada | Usuario `approved` | Llamar a `/api/profiles/me` con el mismo token | Acceso permitido; el cambio de estado se refleja sin renovar el token | `B:verification-access.test.js` | Coincide | Aprobado |
| CP-VER-03 | El rol no evita la verificación | Usuario con rol `moderator` sin verificar | Llamar a una ruta protegida | Acceso denegado | `B:verification-access.test.js` | Coincide | Aprobado |
| CP-VER-04 | Consulta de estado de verificación | Sesión iniciada | `GET /api/auth/verification-status` | Devuelve `pending`, `approved` o `rejected` con `Cache-Control: no-store`; usuario eliminado recibe 401 | `B:verification-access.test.js` | Coincide | Aprobado |
| CP-VER-05 | Mayoría de edad según el documento | Veredicto del proveedor | Procesar resultados `rejected`, `expired` o sin dato | No se aprueba; tampoco con la fecha declarada en el perfil | `B:document-age-validation.test.js` | Coincide | Aprobado |
| CP-VER-06 | Indicadores de verificación en la interfaz | Sesión en el frontend | Abrir la aplicación con los tres estados | Insignia, ícono y aviso (toast) según el estado | `F:VerificationIndicators.spec.ts`, `F:verification.spec.ts` | Coincide | Aprobado |
| CP-PER-01 | Límite de edad: 18 años | — | Crear perfil con fecha que cumple 18 hoy y otra que los cumple mañana | La primera se acepta; la segunda se rechaza | `B:profile-validation.test.js` | Coincide | Aprobado |
| CP-PER-02 | Límite de fotos | — | Crear perfil con 0, 1, 6 y 7 fotos | 1 y 6 se aceptan; 0 y 7 se rechazan | `B:profile-limits.test.js` | Coincide | Aprobado |
| CP-PER-03 | Perfil público solo con campos públicos | Perfil aprobado | `GET /api/profiles/:id` | Solo datos públicos; sin fecha de nacimiento; perfiles eliminados o pendientes no se muestran; identificador inválido da 404 | `B:public-profile.test.js` | Coincide | Aprobado |
| CP-PRI-01 | Revocar consentimiento de ubicación | Consentimiento activo y ubicación guardada | `DELETE /api/consents/location` | La ubicación del perfil se borra; el consentimiento biométrico no se toca; revocar sin consentimiento activo responde 200 | `B:consent-revocation.test.js` | Coincide | Aprobado |
| CP-PRI-02 | Aceptación de aviso y términos | — | Aceptar `privacy` y `terms` | Cada consentimiento guarda su versión (1.0) y la fecha de aceptación, sin revocación | `B:consent-legal.test.js` | Coincide | Aprobado |

## 3. Descubrimiento y match

| ID | Descripción | Precondiciones | Pasos | Resultado esperado | Automatización | Resultado obtenido | Estado |
|---|---|---|---|---|---|---|---|
| CP-DES-01 | Descubrimiento por distancia, edad y género | Perfiles verificados con ubicación | `GET /api/discovery` | Ordenado por distancia; respeta rangos de edad (incluidos los límites), distancia máxima y el interés de género mutuo | `B:discovery.test.js` | — | Por confirmar |
| CP-DES-02 | Exclusiones y no repetición | — | Evaluar un perfil con *like* o *pass* y volver a consultar | El perfil no reaparece; no se muestran cuentas sin verificar, en eliminación, sin ubicación ni el propio perfil; no se exponen datos privados | `B:discovery.test.js` | — | Por confirmar |
| CP-MAT-01 | Like unilateral no crea match | Dos usuarios verificados | Solo uno da *like* | No hay match ni aviso | `B:mutual-match.test.js` | Coincide | Aprobado |
| CP-MAT-02 | Match mutuo | Dos usuarios verificados | Ambos se dan *like* (también de forma simultánea) | Se crea un único match con aviso pendiente para cada persona | `B:mutual-match.test.js` | Coincide | Aprobado |
| CP-MAT-03 | Protecciones de swipe | — | Dar *like* al propio perfil o enviar el identificador de quien da el *like* | Se rechaza | `B:mutual-match.test.js` | Coincide | Aprobado |
| CP-MAT-04 | Avisos de match | Match existente | Listar y marcar avisos como leídos | Cada participante ve su aviso; marcar como leído es idempotente; un tercero no puede listar ni marcar avisos ajenos | `B:match-notifications.test.js`, `F:notifications.spec.ts` | Coincide | Aprobado |
| CP-MAT-05 | Deshacer un match | Match existente | La persona usuaria elige *Deshacer match* | Desaparece para ambos y se conserva el bloqueo; si la API falla, el chat se conserva | `B:unmatch.test.js`, `F:unmatch.spec.ts` | Backend sin ejecutar; frontend coincide | Por confirmar (backend) / Aprobado (frontend) |

## 4. Mensajería y lista de conversaciones

| ID | Descripción | Precondiciones | Pasos | Resultado esperado | Automatización | Resultado obtenido | Estado |
|---|---|---|---|---|---|---|---|
| CP-CHT-01 | Envío en tiempo real | Match con ambos conectados | Emitir `message:send` | El mensaje se guarda antes de confirmarse y llega a emisor y receptor mediante `message:new`; terceros no lo reciben | `B:chat-socket.test.js` | Coincide | Aprobado |
| CP-CHT-02 | Un tercero no accede al chat | Match entre A y B | C intenta enviar o leer el historial | Rechazado | `B:chat-socket.test.js` | Coincide | Aprobado |
| CP-CHT-03 | Reintento idempotente | — | Reenviar el mismo `clientMessageId` | Devuelve el mismo mensaje; un texto distinto con el mismo identificador da conflicto | `B:chat-socket.test.js` | Coincide | Aprobado |
| CP-CHT-04 | Límite de envío | — | Enviar más de 30 mensajes por minuto, incluso desde varias conexiones | Se limita por usuario | `B:chat-socket.test.js` | Coincide | Aprobado |
| CP-CHT-05 | Vigencia de la sesión en el chat | JWT por vencer | Esperar a que venza el token | La conexión se cierra; un token renovado permite volver a conectar | `B:chat-socket.test.js`, `B:chat-concurrency-reconnection.test.js` | Coincide | Aprobado |
| CP-CHT-06 | Reconexión | Corte de red | Reconectar por `websocket` y `polling` | Reconecta sin duplicar suscripciones y recupera los mensajes enviados durante la desconexión | `B:chat-concurrency-reconnection.test.js` | Coincide | Aprobado |
| CP-CHT-07 | Historial paginado | Chat con muchos mensajes | `GET /api/matches/:id/messages` | Páginas de máximo 50 con cursor; un cursor inválido se rechaza | `B:chat-socket.test.js` | Coincide | Aprobado |
| CP-LIS-01 | Lista de conversaciones activas | Varias conversaciones | Abrir `/chats` | Las conversaciones con mensajes se ordenan por la más reciente; los matches sin mensajes aparecen aparte como *Nuevos matches*; se muestra el total de no leídos | `F:RM-75-lista-conversaciones.spec.ts` | Coincide | Aprobado |
| CP-LIS-02 | Elementos de la lista | — | Revisar una conversación con y sin mensajes no leídos | Muestra nombre, vista previa con “Tú:” si corresponde, contador de no leídos, indicador en línea y chip de racha; hora de hoy, “Ayer” o dd/mm | `F:RM-75-lista-conversaciones.spec.ts` | Coincide | Aprobado |
| CP-LIS-03 | Carga y errores de la lista | — | Refrescar sin sesión y con la API caída | Mensajes “Inicia sesión…” y “No pudimos cargar tus conversaciones.”; la lista se vacía al cambiar de cuenta | `F:RM-75-lista-conversaciones.spec.ts`, `F:conversations.spec.ts` | Coincide | Aprobado |
| CP-LIS-04 | Servicio y orden del historial | Matches y conversaciones en la API | Cargar matches, conversaciones e historial | Combina matches y conversaciones activas y ordena el historial para mostrarlo | `B:conversations.test.js`, `F:conversations.spec.ts` | Backend sin ejecutar; frontend coincide | Por confirmar (backend) / Aprobado (frontend) |

## 5. Racha

| ID | Descripción | Precondiciones | Pasos | Resultado esperado | Automatización | Resultado obtenido | Estado |
|---|---|---|---|---|---|---|---|
| CP-RAC-01 | Días consecutivos | Mensajes de ambas personas en días seguidos | Calcular la racha | Cuenta los días seguidos en que **ambas** escribieron; con mensajes de un solo lado no cuenta | `F:StreakBanner.spec.ts`, `F:RM-80-racha-zonas-horarias.spec.ts` | Coincide | Aprobado |
| CP-RAC-02 | Días sin mensajes | Hueco de un día | Calcular la racha | Un día sin mensajes la rompe; si hoy aún no cumplen pero ayer sí, sigue viva | `F:RM-80-racha-zonas-horarias.spec.ts`, `B:streak-service.test.js` | Frontend coincide; backend sin ejecutar | Aprobado (frontend) / Por confirmar (backend) |
| CP-RAC-03 | Zonas horarias | Mensajes cerca de la medianoche | Calcular la racha en `America/Mexico_City`, `UTC`, `Asia/Tokyo` y `America/New_York` | El mismo mensaje cae en el día local de cada zona; los cambios de horario (días de 23 y 25 horas) y el cambio de año no rompen la racha | `F:RM-80-racha-zonas-horarias.spec.ts`, `B:streak-service.test.js` | Frontend coincide; backend sin ejecutar | Aprobado (frontend) / Por confirmar (backend) |
| CP-RAC-04 | Umbral de la racha (3 a 5 días) | Configuración del servidor | `GET /api/config/streak` | Acepta solo enteros de 3 a 5; cualquier otro valor, un error de servidor o un error de red dejan el botón bloqueado | `F:RM-85-boton-invitar-umbral.spec.ts` | Coincide | Aprobado |
| CP-RAC-05 | Botón “Invitar a cita” | Racha y umbral conocidos | Revisar el botón con racha igual y un día menor al umbral | Se habilita justo al alcanzar el umbral (3, 4 o 5) y sigue bloqueado un día antes; queda bloqueado y avisa si no hay umbral | `F:RM-85-boton-invitar-umbral.spec.ts`, `F:StreakBanner.spec.ts` | Coincide | Aprobado |

## 6. Citas

| ID | Descripción | Precondiciones | Pasos | Resultado esperado | Automatización | Resultado obtenido | Estado |
|---|---|---|---|---|---|---|---|
| CP-CIT-01 | Crear invitación válida | Racha alcanzada y lugar válido | `POST /api/matches/:id/invitations` | Se guarda la invitación visible para ambos participantes; sin racha o con lugar inválido se rechaza | `B:date-invitations.test.js` | — | Por confirmar |
| CP-CIT-02 | Pantalla “Nueva cita” | Dos matches, uno sin racha suficiente | Abrir `/cita/nueva` | Solo se puede invitar a quien alcanzó la racha; el botón de enviar requiere persona, lugar, día y hora; se envía la fecha en formato ISO y se vuelve al chat; los errores del servidor se muestran | `F:RM-91-invitar-a-cita.spec.ts` | Coincide | Aprobado |
| CP-CIT-03 | Aceptar o rechazar una invitación | Invitación recibida pendiente | Pulsar *Aceptar* o *Rechazar* | Se envía la acción con la revisión recibida; la tarjeta pasa a “Cita aceptada” o “Cita rechazada” y desaparecen los botones | `F:ChatInvitations.spec.ts`, `F:RM-94-responder-invitacion.spec.ts` | Coincide | Aprobado |
| CP-CIT-04 | Proponer otra hora | Invitación recibida pendiente | Elegir *Proponer otra hora* e ingresar una fecha futura | Se envía `propose` con la fecha en ISO y la revisión; una fecha pasada o vacía no se envía y muestra aviso | `F:RM-94-responder-invitacion.spec.ts` | Coincide | Aprobado |
| CP-CIT-05 | Conflicto de revisión | La otra persona respondió primero | Responder con una revisión desactualizada | El servidor responde 409; se muestra el mensaje y se recarga la invitación actualizada | `F:RM-94-responder-invitacion.spec.ts` | Coincide | Aprobado |
| CP-CIT-06 | Verificación por GPS | Cita aceptada | Verificar con los escenarios *ambos en el lugar*, *sin señal*, *lejos* y *tarde* | Con ambos en el lugar la asistencia queda verificada; en los otros tres queda en `gps_failed`. Geocerco de 150 m y tolerancia de 30 min | `F:RM-100-confirmacion-manual.spec.ts` | Coincide | Aprobado |
| CP-CIT-07 | Confirmación manual si falla el GPS | Asistencia en `gps_failed` | Marcar la casilla y confirmar; esperar a la otra persona | Pasa a `manual_pending` y luego a `manual_confirmed` cuando ambos confirman; no se puede confirmar si el GPS no falló ni dos veces | `F:RM-100-confirmacion-manual.spec.ts` | Coincide | Aprobado |

## 7. Reseñas y moderación

| ID | Descripción | Precondiciones | Pasos | Resultado esperado | Automatización | Resultado obtenido | Estado |
|---|---|---|---|---|---|---|---|
| CP-RES-01 | Calificar solo con asistencia confirmada | Cita con asistencia verificada o confirmada manualmente | Abrir `/cita/:id/calificar` | Sin asistencia confirmada se pide verificar primero y no aparece el formulario; con asistencia se puede calificar | `F:RM-103-calificar-cita.spec.ts` | Coincide | Aprobado |
| CP-RES-02 | Enviar la reseña | Formulario abierto | Elegir estrellas, etiquetas y comentario; enviar | El botón exige calificación; se guarda con el comentario sin espacios sobrantes; solo se puede calificar una vez | `F:RM-103-calificar-cita.spec.ts` | Coincide | Aprobado |
| CP-RES-03 | Publicación simultánea | Una de las dos personas ya calificó | Calificar y esperar la reseña de la otra persona | Mientras falta una, la propia queda privada y la ajena “pendiente”; al calificar ambas se publican a la vez; no se pueden editar | `F:RM-105-publicacion-expiracion.spec.ts` | Coincide | Aprobado |
| CP-RES-04 | Filtro de palabras prohibidas al escribir | Formulario abierto | Escribir un comentario con una grosería | Se muestra el error, el botón de enviar se bloquea y no se guarda la reseña | `F:RM-103-calificar-cita.spec.ts`, `F:RM-108-filtro-modismos-mexicanos.spec.ts` | Coincide | Aprobado |
| CP-RES-05 | Filtro con modismos mexicanos y evasiones | — | Probar groserías mexicanas con mayúsculas, acentos, números, repeticiones y plurales | Se detectan; frases legítimas (“computadora”, “reputación”, “mezcal”…) no generan falsos positivos | `F:RM-108-filtro-modismos-mexicanos.spec.ts`, `B:review-moderation.test.js` | Coincide | Aprobado |
| CP-RES-06 | Palabras prohibidas en la reseña ajena | La otra reseña contiene groserías | Ver las reseñas publicadas | Se muestran enmascaradas (`i*****`) con el aviso “Filtrado automáticamente” | `F:RM-105-publicacion-expiracion.spec.ts` | Coincide | Aprobado |
| CP-RES-07 | Detección de “zorra” y acentos combinados en el frontend | — | Escribir “zorra” o “cabrón” | Deben bloquearse (el backend ya lo hace) | `F:RM-108-filtro-modismos-mexicanos.spec.ts` (`it.fails`) | El frontend no lo detecta | Aprobado (D-01 y D-02 corregidos el 04/12) |
| CP-RES-08 | Ventana de 7 días para calificar | Cita realizada | Calificar dentro y después de 7 días | Dentro de 7 días se permite; después se rechaza | `F:RM-103-calificar-cita.spec.ts`, `F:RM-105-publicacion-expiracion.spec.ts` (`it.todo`) | No implementado | Por revisar: la ventana de 7 días ya existe en el backend (D-05), pero no tiene prueba automatizada |