# Rate&Rated · Patrones de diseño

> **Cambio de nombre:** el proyecto, antes **RateM**, ahora es **Rate&Rated**. Los repositorios conservan el nombre original.

Este documento lista los patrones de diseño que **ya están aplicados** en el código, por qué se eligieron y dónde se encuentran. Se incluyen solo patrones con evidencia en los repositorios `ratem-backend` y `Frontend`.

## Resumen

| # | Patrón | Pila | Dónde |
|---|---|---|---|
| 1 | Arquitectura en capas (MVC con capa de servicio) | Backend | `src/modules/*` |
| 2 | MVVM | Frontend | `views`, `components`, `stores`, `composables`, `services` |
| 3 | Strategy / Factory (proveedor de verificación) | Backend | `verification/providers` |
| 4 | Observer (publicación y suscripción) | Backend y frontend | `realtime/socket.js`, Pinia, reactividad de Vue |
| 5 | Chain of Responsibility (middlewares) | Backend | `middlewares/auth.js`, `require-verification.js` |
| 6 | Adapter (cliente de Google Places) | Backend | `places/google-places.client.js` |
| 7 | Singleton | Backend y frontend | Conexión a MongoDB, transporte de correo, stores de Pinia |
| 8 | Caché de búsqueda (cache-aside) | Backend | `places/place-search.model.js` |
| 9 | Tarea programada idempotente (Scheduler) | Backend | `streaks/streak.scheduler.js` |
| 10 | Guardia de navegación (Guard) | Frontend | `router/index.ts`, `router/guards.ts` |

---

## 1. Arquitectura en capas (MVC con capa de servicio) · Backend

Cada módulo del backend separa responsabilidades en archivos distintos:

```
auth.routes.js      → define la ruta, valida la entrada y aplica middlewares
auth.controller.js  → traduce HTTP ↔ servicio (códigos de estado y respuestas)
auth.service.js    → reglas de negocio (bcrypt, tokens, estados)
user.model.js      → esquema y persistencia con Mongoose
```

**Justificación.** Las reglas de negocio no dependen de Express, así que pueden probarse sin levantar el servidor (por ejemplo `review-moderation.js`, `streak.service.js`) y los cambios de ruta no afectan la lógica. **Dónde:** `auth`, `profiles`, `swipes`, `consents`, `verification`, `places`.

## 2. MVVM · Frontend

| Rol | En Rate&Rated |
|---|---|
| Vista (View) | Componentes y vistas `.vue` (`ChatView.vue`, `ReviewView.vue`…) |
| ViewModel | Stores de Pinia (`stores/chat.ts`, `stores/dates.ts`) y composables (`useStreakThreshold.ts`) con estado reactivo y acciones |
| Modelo (Model) | Tipos (`types/*.ts`), servicios de API (`services/*.ts`) y utilidades puras (`utils/streak.ts`, `utils/moderation.ts`) |

**Justificación.** La interfaz solo muestra el estado; la lógica queda en stores y utilidades que se prueban sin montar componentes (`RM-80`, `RM-108`).

## 3. Strategy / Factory · Proveedor de verificación

`providers/index.js` devuelve el proveedor según `KYC_PROVIDER`:

```js
const providers = { didit: require('./didit.provider') };
function getProvider() { /* elige por nombre y falla si no existe */ }
```

Cada proveedor implementa la misma interfaz (crear sesión, validar webhook, interpretar el resultado). **Justificación:** el riesgo R-12 del análisis de riesgos (proveedor inaccesible por costo) se mitiga porque cambiar de proveedor no obliga a tocar el resto del sistema ni sus pruebas.

## 4. Observer · Mensajería y estado

- **Backend:** Socket.io publica `message:new` en las salas `user:<id>` de emisor y receptor; los clientes se suscriben al conectar.
- **Frontend:** los stores de Pinia y la reactividad de Vue notifican a los componentes cuando cambia el estado (por ejemplo, `chat.conversations` actualiza la lista y el contador de no leídos).

**Justificación.** El chat en tiempo real necesita avisar a varios clientes sin acoplarlos entre sí.

## 5. Chain of Responsibility · Middlewares

Las rutas protegidas encadenan funciones que pueden continuar o cortar la petición:

```
authenticate → requireVerification → controlador
```

`authenticate` valida el JWT y carga la cuenta; `requireVerification` exige identidad aprobada. **Justificación:** cada control se escribe y prueba una sola vez y se reutiliza (`verification-access.test.js`).

## 6. Adapter · Google Places

`google-places.client.js` aísla la API de Google (`searchNearby`, `getPlaceDetails`, `getPhotoUri`) y entrega datos con el formato que usa la aplicación. **Justificación:** si cambia el proveedor de mapas, solo se modifica este archivo. El módulo de lugares valida los identificadores con un patrón antes de llamarlo.

## 7. Singleton

- Conexión a MongoDB (`config/db.js`): una sola conexión compartida por todo el proceso.
- Transporte de correo (`config/mail.js`): se crea una vez y se reutiliza.
- Stores de Pinia: cada store existe una sola vez por aplicación.

## 8. Caché de búsqueda (cache-aside) · Lugares

`place.service.js` guarda cada búsqueda en `PlaceSearch` y la reutiliza durante 30 días (`CACHE_DAYS`); si venció, consulta de nuevo al proveedor. **Justificación:** reduce el costo y los límites de la API de Google (prueba `places-cache.test.js`).

## 9. Tarea programada idempotente · Racha diaria

`streak.scheduler.js` ejecuta cada día a las 00:05 (`node-cron`, con la zona horaria del proyecto) y al arrancar; una bandera `running` evita ejecuciones simultáneas y `streak-job.model.js` registra los días ya procesados para que recuperar días pendientes no cuente dos veces (prueba `streak-service.test.js`).

## 10. Guard · Navegación

`router.beforeEach` intercepta el cambio a `/descubrir`, `/perfil/crear` y `/perfil/editar`: sin sesión redirige a `/login`; sin identidad aprobada, a `/verificacion`; sin perfil, a `/perfil/crear`; y ante un 401 cierra la sesión. El archivo `router/guards.ts` define una versión reutilizable (`verificationGuard`, basada en `meta.requiresAuth` y `meta.requiresVerified`) con pruebas, que queda pendiente de conectar al resto de las rutas (defecto D-09).

---

## Patrones considerados y no aplicados

| Patrón | Decisión |
|---|---|
| Repository | Los servicios usan directamente los modelos de Mongoose; para el tamaño del proyecto una capa extra no aporta valor |
| Microservicios | Descartado: el equipo es de 4 personas y se prioriza un monolito modular |