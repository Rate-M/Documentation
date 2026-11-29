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
| D-01 | El filtro del frontend no detecta “zorra” | Media | Frontend · moderación | Abierto | Pruebas RM-108 |
| D-02 | El filtro del frontend no detecta acentos combinados (`cabrón`) | Baja | Frontend · moderación | Abierto | Pruebas RM-108 |
| D-03 | `package-lock.json` del backend desincronizado: `npm ci` falla | Baja | Backend · dependencias | Abierto | Preparación del entorno de pruebas |
| D-04 | Los correos no llegan a usuarios reales: la confirmación usa una cuenta de prueba (Ethereal) y el enlace de recuperación solo se imprime en consola | Alta | Backend · autenticación | Abierto | Revisión de código para la Unidad 3 |
| D-05 | La ventana de 7 días para calificar y la expiración de reseñas no están implementadas | Media | Frontend y backend · reseñas | Abierto | Pruebas RM-103 y RM-105 |
| D-06 | El backend no expone rutas de reseñas ni de confirmación de asistencia; el frontend las simula en modo demo | Alta | Backend · citas y reseñas | Abierto | Revisión de integración |
| D-07 | El frontend no ofrece eliminar la cuenta, revocar consentimientos ni cerrar sesión desde la interfaz | Media | Frontend · cuenta | Abierto | Revisión de la Unidad 3 |
| D-09 | `verificationGuard` no está conectada al router: solo tres rutas del frontend tienen guardia | Media | Frontend · router | Abierto | Revisión de la Unidad 3 |
| D-08 | El README del frontend es una copia de la documentación y el backend no tiene README ni `.env.example` | Media | Documentación | En corrección | Revisión de la Unidad 3 |

## 4. Detalle

### D-01 · El filtro del frontend no detecta “zorra”
- **Pasos para reproducir:** escribir un comentario con la palabra “zorra” en la pantalla *Calificar* (o llamar a `findProhibited('Es una zorra')` en `src/utils/moderation.ts`).
- **Resultado esperado:** la palabra se detecta y bloquea el envío, como ocurre en el backend (`review-moderation.js` devuelve 422).
- **Resultado obtenido:** no se detecta.
- **Causa:** el frontend colapsa las letras repetidas de la palabra escrita (“zorra” → “zora”) pero el diccionario conserva “zorra” sin normalizar, así que nunca coinciden. El backend normaliza también el diccionario.
- **Corrección propuesta:** normalizar los términos del diccionario con la misma función `normalize` al construirlo.
- **Evidencia:** prueba `it.fails('detecta "zorra"')` en `RM-108-filtro-modismos-mexicanos.spec.ts`; al corregirse la prueba pasará a fallar y se debe quitar `.fails`.

### D-02 · Acentos combinados en el filtro del frontend
- **Pasos para reproducir:** `findProhibited('cabrón')` (la “ó” escrita como “o” más un acento aparte, por ejemplo al copiar y pegar desde ciertos teclados).
- **Resultado esperado:** se detecta, como en el backend.
- **Resultado obtenido:** no se detecta: la expresión regular de palabra no incluye marcas combinantes (`\p{M}`) y parte la palabra en `cabro` y `n`.
- **Corrección propuesta:** usar `/[\p{L}\p{M}\p{N}@$]+/gu`, igual que el backend.
- **Evidencia:** `it.fails` en `RM-108-filtro-modismos-mexicanos.spec.ts`.
- **Nota:** el backend sigue siendo la protección real; D-01 y D-02 afectan solo la advertencia temprana en el navegador.

### D-03 · `package-lock.json` del backend desincronizado
- **Pasos para reproducir:** en una copia limpia del repositorio ejecutar `npm ci`.
- **Resultado obtenido:** `npm ci` falla porque el archivo de bloqueo no coincide con `package.json` (faltan `@emnapi/core` y `@emnapi/runtime`). `npm install` funciona.
- **Impacto:** un flujo de integración continua que use `npm ci` fallaría.
- **Corrección propuesta:** ejecutar `npm install` y subir el `package-lock.json` actualizado.

### D-04 · Los correos no llegan a usuarios reales
- **Ubicación:** `src/config/mail.js` y `src/modules/auth/auth.service.js` (función `forgotPassword`).
- **Resultado obtenido:**
  - El correo de confirmación se envía con una cuenta temporal de Ethereal (`nodemailer.createTestAccount()`), un buzón de pruebas al que no llega nadie real.
  - El enlace de recuperación de contraseña se escribe con `console.log` (“temporal, solo en consola”) y no se envía.
- **Impacto:** fuera del entorno de desarrollo, nadie recibe el enlace de confirmación ni el de recuperación.
- **Corrección propuesta:** configurar un servidor SMTP real mediante variables de entorno (host, puerto, usuario, contraseña y remitente) y enviar también el correo de recuperación con una plantilla.

### D-05 · Ventana de 7 días y expiración de reseñas
- **Historia:** US-26 (calificar dentro de 7 días) y US-27 (publicación y expiración).
- **Resultado obtenido:** ni el frontend ni el backend limitan el plazo ni expiran reseñas sin contraparte.
- **Evidencia:** pruebas `it.todo` en `RM-103-calificar-cita.spec.ts` y `RM-105-publicacion-expiracion.spec.ts`.

### D-06 · Reseñas y asistencia solo en modo demo
- **Resultado obtenido:** la carpeta `src/modules/reviews` solo contiene `review-moderation.js`; no hay rutas para crear reseñas ni confirmar la asistencia. El frontend (`stores/dates.ts`) resuelve ambas con datos de ejemplo.
- **Impacto:** el flujo completo de la cita no se puede probar contra el backend real.

### D-07 · Derechos de la persona usuaria sin pantalla
- **Resultado obtenido:** el backend implementa `POST /api/users/me/deletion-requests` y `DELETE /api/consents/:type`, pero ningún archivo del frontend los consume (`grep -rn "deletion-requests" Frontend/src` solo aparece en un servicio de verificación sin pantalla asociada) y no se encontró un botón de *Cerrar sesión* en las vistas (`logout` solo se invoca de forma programática).
- **Impacto:** la persona usuaria no puede ejercer desde la aplicación sus derechos de cancelación y revocación (LFPDPPP), aunque la API lo permite.
- **Corrección propuesta:** agregar en el perfil las acciones *Cerrar sesión*, *Revocar ubicación* y *Eliminar mi cuenta* (con contraseña).

### D-08 · Documentación de los repositorios
- **Resultado obtenido:** `Frontend/README.md` replica el documento de diseño; `ratem-backend` no tiene README; ninguno incluye `.env.example`.
- **Corrección:** se entregan README nuevos con instalación, variables de entorno, pruebas y diagramas.

### D-09 · Guardia de navegación sin conectar
- **Resultado obtenido:** `src/router/guards.ts` exporta `verificationGuard` y tiene pruebas (`verification.spec.ts`), pero ningún archivo la importa; las rutas no declaran `meta.requiresAuth` ni `meta.requiresVerified`. El router solo protege `Discover`, `ProfileCreate` y `ProfileEdit` con una guardia en línea.
- **Impacto:** `/chats`, `/chat/:id`, `/citas`, `/lugares`, `/notificaciones`, `/cita/*` se pueden abrir sin sesión; los datos siguen protegidos porque el backend responde 401 o 403, pero la persona ve pantallas vacías o con errores en vez de ser redirigida.
- **Corrección propuesta:** registrar `router.beforeEach(verificationGuard)` y marcar las rutas con `meta: { requiresVerified: true }`.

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