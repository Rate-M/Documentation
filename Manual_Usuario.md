# Rate&Rated · Manual de usuario

> **Cambio de nombre:** el proyecto, antes **RateM**, ahora es **Rate&Rated**.

Rate&Rated es una aplicación web de citas con **verificación de identidad**, **chat con racha** y **reseñas mutuas** después de cada cita. Este manual explica los flujos principales en el orden en que los vive una persona usuaria.

> **Para completar antes de entregar:** agregar una captura de pantalla en cada paso marcado con 📷 y los datos de acceso de la cuenta de prueba del entorno desplegado.

## Requisitos

- Un navegador actualizado (Chrome, Edge, Firefox o Safari).
- Un correo electrónico al que tengas acceso.
- Ser **mayor de 18 años** y contar con un documento oficial vigente para verificar tu identidad.
- Para verificar la asistencia a una cita: permitir la ubicación del navegador.

## Cuentas de prueba

| Dato | Valor |
|---|---|
| Dirección de la aplicación | _(la que se defina para la entrega)_ |
| Correo de prueba | _(completar)_ |
| Contraseña de prueba | _(completar)_ |

**Modo demo.** Si el frontend se ejecuta con `VITE_USE_MOCKS=true`, la aplicación funciona sin servidor con conversaciones y citas de ejemplo (por ejemplo, Valeria, Mariana, Diego y Sofía). Sirve para conocer las pantallas, pero no guarda datos reales.

---

## 1. Crear tu cuenta · `/registro`

1. Entra a **Crear cuenta**.
2. Escribe tu correo y una contraseña de **al menos 8 caracteres**.
3. Marca la aceptación del **aviso de privacidad** y de los **términos de servicio**. Son obligatorias y se registran por separado.
4. Pulsa **Crear cuenta**. 📷

## 2. Confirmar tu correo · `/confirmar-correo`

Te enviamos un enlace de confirmación. Ábrelo: es de **un solo uso** y vence a las **24 horas**. Cuando funcione verás la pantalla *Correo confirmado*. 📷

## 3. Iniciar sesión · `/login`

1. Escribe tu correo y contraseña. Puedes mostrar u ocultar la contraseña con el ícono del ojo.
2. Si te equivocas varias veces seguidas, espera un minuto: hay un límite de **5 intentos por minuto**.
3. Si activaste **Google Authenticator**, la app te pide además el **código de 6 dígitos**. Si perdiste el teléfono, usa **Usar un código de recuperación** (cada código sirve una sola vez).

**¿Olvidaste tu contraseña?** Pulsa **Recuperar contraseña** (`/recuperar`), escribe tu correo y abre el enlace que recibirás (vigencia de 1 hora). Elige una contraseña nueva (`/cambiar-contrasena/…`). Por seguridad, la aplicación responde igual aunque el correo no exista.

## 4. Verificar tu identidad · `/verificacion`

Sin identidad verificada **no puedes descubrir perfiles, chatear ni tener citas**.

1. Entra a **Verificación** y sigue las instrucciones del proveedor de verificación. La mayoría de edad se comprueba con tu documento, no con lo que escribas en el perfil.
2. Tu estado puede ser **Pendiente**, **Aprobada** o **Rechazada**; se muestra con una insignia y, cuando cambia, con un aviso en pantalla. 📷
3. Si fue **Rechazada**, sigue las indicaciones en pantalla para volver a intentarlo.

## 5. Crear tu perfil · `/perfil/crear`

1. Sube de **1 a 6 fotos** en formato JPG o PNG, de máximo 5 MB cada una.
2. Completa los datos que te pide el formulario (por ejemplo, fecha de nacimiento, intereses y preferencias).
3. Para ver personas cercanas, **comparte tu ubicación aproximada**. Puedes cambiarla o borrarla después.
4. Al terminar verás la pantalla **¡Tu perfil está listo!**.
5. Puedes editar tu perfil en `/perfil/editar`. 📷

## 6. Descubrir y hacer match · `/descubrir`

- Se muestran perfiles verificados que cumplen tus preferencias de edad, distancia y género (el interés debe ser mutuo).
- Pulsa **Me gusta** o descarta. Los perfiles que ya evaluaste no vuelven a aparecer.
- Si **ambos** se dan Me gusta, hay **match**. Recibes un aviso en `/notificaciones`. 📷
- Con el botón **Filtros** ajustas la **edad mínima y máxima** y la **distancia**; la edad mínima es de 18 años.
- Cuando ya no hay más perfiles verás *Por hoy es todo*.

## 7. Chatear · `/chats` y `/chat/:id`

1. En **Mensajes** verás *Nuevos matches* (todavía sin conversación) y tus **conversaciones**, ordenadas de la más reciente a la más antigua, con la vista previa, la hora, el contador de mensajes sin leer y un indicador si la persona está en línea.
2. Abre una conversación y escribe. Los mensajes llegan en tiempo real; si pierdes conexión, se recuperan al volver.
3. Puedes buscar una conversación por nombre.
4. **Deshacer match** elimina la pareja para ambos. 📷

## 8. La racha

- La **racha** cuenta los días consecutivos en que **las dos personas** se escribieron (un día cuenta solo si ambas escribieron; el día termina a la medianoche de tu zona horaria).
- Un día sin mensajes **reinicia** la racha. Si hoy aún no cumplen pero ayer sí, la racha sigue viva.
- En el chat verás una barra con tu avance y el mensaje *Escribe hoy para no perder la racha* o *Hoy ya cumplieron*.
- Al llegar al mínimo de días (entre **3 y 5**, lo define el servidor) se desbloquea el botón **Invitar a cita**. 📷

## 9. Elegir un lugar · `/lugares`

Explora lugares para citas por categoría (cafeterías, parques, restaurantes) y revisa dirección, horario y recomendaciones de seguridad. Desde ahí puedes iniciar una invitación.

## 10. Invitar a una cita · `/cita/nueva`

1. Elige a la persona (solo aparecen habilitadas las que alcanzaron la racha mínima).
2. Elige el **lugar**, el **día** (los próximos 7) y la **hora**, y agrega un mensaje opcional de hasta 140 caracteres.
3. Revisa el resumen y pulsa **Enviar invitación**. Volverás al chat. 📷

## 11. Responder una invitación

En el chat verás la tarjeta *Invitación a cita* con la fecha, un enlace al lugar en el mapa y tres opciones:

- **Aceptar** → la tarjeta pasa a *Cita aceptada*.
- **Rechazar** → pasa a *Cita rechazada*.
- **Proponer otra hora** → elige una fecha y hora **futura** y pulsa **Enviar propuesta**.

Si la otra persona respondió primero, la tarjeta se actualiza sola y verás el aviso correspondiente. En `/citas` (**Mis citas**) están todas tus invitaciones y citas. 📷

## 12. Verificar la asistencia · `/cita/:id/verificar`

> En la versión publicada (`https://rateandrated.com`) la verificación se hace **dentro de la conversación**, en la tarjeta de la cita; la ruta `/cita/:id/verificar` solo se usa en el modo demo.

El día de la cita, ambas personas pulsan **Verificar mi ubicación** cuando estén en el lugar.

- Se comprueba que estés a **menos de 150 m** del lugar y dentro de **30 minutos** de la hora acordada. Tu ubicación solo se usa en ese momento y **no se guarda**.
- Si ambas personas cumplen: **¡Asistencia verificada!**
- Si falla el GPS (sin señal, lejos o tarde), puedes **Reintentar verificación** o hacer la **confirmación manual**: marca *Confirmo que asistí a la cita…* y pulsa **Confirmar asistencia**. La otra persona también debe confirmar (tiene 24 horas). 📷

## 13. Calificar la cita · `/cita/:id/calificar`

> Igual que la asistencia: en la versión publicada la reseña se escribe desde la tarjeta de la cita en el chat.

Solo puedes calificar una cita cuya asistencia fue confirmada.

1. Elige de 1 a 5 estrellas (Mala, Regular, Buena, Muy buena, Excelente).
2. Opcionalmente, elige etiquetas (Puntual, Amable, Buena conversación, Me sentí seguro/a, etc.) y escribe un comentario de hasta 300 caracteres.
3. **No se permiten insultos ni lenguaje ofensivo**: si el comentario los incluye, verás un aviso y no podrás enviarlo.
4. Pulsa **Enviar reseña**. Tu reseña queda **privada** hasta que la otra persona también califique; entonces **se publican las dos a la vez**. 📷
5. Las reseñas **no se pueden editar ni eliminar**. Si la reseña de la otra persona trae palabras ofensivas, aparecen ocultas con asteriscos y un aviso de filtrado.

## 14. Privacidad y tus datos

- Tu fecha de nacimiento no se muestra en tu perfil; solo tu edad.
- Puedes revocar el consentimiento de ubicación (se borra tu ubicación) y solicitar la eliminación de tu cuenta: se borran tu perfil, fotos, mensajes, matches y consentimientos. Ambas acciones están en **Ajustes** (`/ajustes`): *Privacidad y ubicación* y *Solicitar eliminación*. Desde la barra lateral también puedes **cerrar sesión**.
- En **Ajustes** puedes activar **Google Authenticator**: genera un código QR, escanéalo con la app, confirma con un código de 6 dígitos y **guarda tus códigos de recuperación** (se muestran una sola vez). Para desactivarlo se pide un código de la app o de recuperación.

## Preguntas frecuentes

| Pregunta | Respuesta |
|---|---|
| No puedo entrar a Descubrir ni al chat | Tu identidad aún no está **Aprobada**. Revisa `/verificacion` |
| El botón *Invitar a cita* está bloqueado | Aún no alcanzan la racha mínima, o no se pudo verificar el mínimo. Sigan escribiéndose cada día |
| Perdí la racha | Un día en que alguna de las dos personas no escribió la reinicia |
| No llega el correo | Revisa la carpeta de spam y vuelve a solicitarlo. En el entorno de desarrollo el correo no se envía a buzones reales |
| Falló el GPS en la cita | Usa **Reintentar verificación** o la **confirmación manual** |
| Mi comentario fue rechazado | Contiene lenguaje no permitido; reescríbelo sin insultos |