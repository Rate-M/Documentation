# Rate&Rated · Plan de pruebas

> **Cambio de nombre:** el proyecto, antes llamado **RateM**, ahora se llama **Rate&Rated**. Los repositorios de GitHub conservan sus nombres originales (`Rate-M/ratem-backend`, `Rate-M/Frontend`, `Rate-M/Documentation`) y las claves de Jira siguen siendo `RM-#`.

**Asignatura:** Desarrollo Web Integral · **Profesor:** Jesús Del Toro Robledo · **Metodología:** Scrum
**Equipo:** Nidia Elizabeth Ruiz Barraza · Ángel Gabriel Tovar Campirano · Natalia Cabral Veliz · Mario Antonio Portillo Romero
**Versión del plan:** 1.0 · **Fecha:** 28/11/2026

---

## 1. Objetivo

Verificar que Rate&Rated cumple los requisitos funcionales y no funcionales del MVP (historias US-01 a US-35 del Product Backlog) y que los flujos críticos —registro, verificación de identidad, match, chat, racha, invitación a cita, confirmación de asistencia y reseñas— se comportan de forma correcta, segura y repetible.

## 2. Alcance

**Dentro del alcance**

| Área | Qué se prueba |
|---|---|
| Autenticación y cuenta | Registro, confirmación de correo, inicio de sesión, recuperación de contraseña, eliminación de cuenta |
| Verificación de identidad | Estados `pending`, `approved` y `rejected`; bloqueo de rutas sin verificación; validación de mayoría de edad |
| Perfil y consentimientos | Validaciones, límite de fotos, ubicación, aviso de privacidad y términos, revocación |
| Descubrimiento y match | Filtros, no repetición, match mutuo, notificaciones, deshacer match |
| Mensajería | Entrega en tiempo real, persistencia, reconexión, límites de envío, aislamiento entre parejas |
| Racha | Cómputo por día local, zonas horarias, días sin mensajes, umbral configurable de 3 a 5 días |
| Citas | Invitación, respuesta (aceptar, rechazar, proponer otra hora), verificación por GPS, confirmación manual |
| Reseñas | Calificación, publicación simultánea, filtro de palabras prohibidas |

**Fuera del alcance (Sprint 6 y posteriores)**

Reportes y bloqueos entre usuarios, moderación avanzada, pruebas de carga y rendimiento, pruebas en dispositivos móviles físicos y pruebas de accesibilidad automatizadas.

## 3. Estrategia: niveles y tipos de prueba

| Nivel / tipo | Objetivo | Herramientas | Dónde vive |
|---|---|---|---|
| Unitarias (backend) | Validar funciones y servicios aislados (moderación, edad, racha, tokens) | Jest 30 | `ratem-backend/tests` |
| Unitarias (frontend) | Validar utilidades, stores de Pinia, composables y componentes | Vitest 5, @vue/test-utils, jsdom | `Frontend/src/__tests__` |
| Integración (backend) | Validar rutas HTTP con middleware, modelos y base de datos real en memoria | Jest, supertest, mongodb-memory-server | `ratem-backend/tests` |
| Integración (tiempo real) | Validar el chat por Socket.io: entrega, reconexión y límites | Jest, socket.io-client | `chat-socket.test.js`, `chat-concurrency-reconnection.test.js` |
| Funcionales | Recorrer los casos de uso principales contra la aplicación en ejecución | Manual guiado por los casos de [Casos-de-prueba.md](./Casos-de-prueba.md) | Entorno de desarrollo con MongoDB Atlas |
| Seguridad | Autenticación, autorización, protección de rutas, tokens, limitación de intentos | Jest + revisión manual (ver [Seguridad.md](../Seguridad.md)) | `ratem-backend/tests` |
| Regresión | Repetir toda la batería antes de cada merge a `main` | `npm test` / `npx vitest run` | Local y en integración continua (GitHub Actions, `.github/workflows/ci.yml`); cada merge a `main` despliega a producción por SSH tras pasar las pruebas |

**Pruebas end-to-end (E2E).** El frontend incluye Playwright (`e2e/ratem.pw.ts`, `playwright.config.ts`) con cuatro escenarios: *soporte aprueba una solicitud y habilita el acceso al perfil*, *dos personas registran asistencia GPS y publican sus reseñas*, *el catálogo permite buscar un lugar lejano y elegirlo para una cita* y *Soporte comprueba el marcador y publica un lugar con fotos*. Los demás recorridos (registro, recuperación de contraseña, rutas protegidas, descubrimiento y chat) se ejecutan de forma manual con los casos funcionales y quedan como ampliación de la suite E2E. **Brecha frente a la rúbrica de la Unidad 4:** los escenarios que la rúbrica menciona de forma explícita (autenticación y recuperación de contraseña, rutas seguras) aún no están automatizados. Los escenarios propuestos son: (1) registro, confirmación de correo, inicio y cierre de sesión; (2) solicitud de recuperación, cambio de contraseña con el enlace y nuevo inicio de sesión; (3) intento de abrir una ruta protegida sin sesión, que debe redirigir al inicio de sesión. Además, el flujo de integración continua todavía no ejecuta los E2E.

## 4. Entornos

| Entorno | Base de datos | Uso |
|---|---|---|
| Pruebas automatizadas | MongoDB en memoria (`mongodb-memory-server`) o modelos simulados con `jest.mock` | `npm test` |
| Desarrollo / funcional | **MongoDB Atlas** (clúster del proyecto), API en `http://localhost:3000` | Pruebas funcionales manuales |
| Frontend en modo demo | Datos de ejemplo en memoria (`VITE_USE_MOCKS=true`) | Pruebas de interfaz sin backend |

Las pruebas automatizadas no se conectan a Atlas: nunca modifican datos reales.

## 5. Criterios

**Criterios de entrada**
- La historia o tarea está en la columna *En revisión* del tablero de Jira.
- La rama compila (`npm run build` en frontend) y el linter no reporta errores.

**Criterios de aceptación (salida)**
- Todas las pruebas automatizadas pasan, salvo los defectos abiertos registrados en [Registro-de-defectos.md](./Registro-de-defectos.md) y marcados como conocidos.
- No hay defectos de severidad **Crítica** abiertos.
- Los casos funcionales de la historia están en estado *Aprobado*.
- El pull request cumple la Definition of Done del proyecto.

**Criterio de suspensión.** Si falla el inicio de sesión o la conexión a la base de datos, se detienen las pruebas funcionales hasta corregirlo.

## 6. Responsables

| Responsabilidad | Quién |
|---|---|
| Mantener el plan y consolidar evidencias | Equipo de documentación |
| Escribir y mantener pruebas de cada tarea | Quien desarrolla la tarea (código `RM-#`) |
| Pruebas del frontend de chat, racha, citas y reseñas (RM-75, 80, 85, 91, 94, 100, 103, 105, 108) | Ángel Gabriel Tovar Campirano |
| Validar y hacer el merge de cada pull request | Owner del repositorio |

## 7. Cronograma

| Fecha | Actividad |
|---|---|
| Sprint 5 (23/11 – 04/12/2026) | Pruebas de citas, confirmación y reseñas; cierre del MVP |
| 01/12/2026 | Entrega de avances del proyecto con plan, casos, defectos y evidencias |
| 04/12/2026 | Regresión completa y Sprint Review (hito H5) |
| Sprint 6 (07/12 – 18/12/2026) | Cobertura adicional, moderación avanzada y piloto con usuarios de prueba (hito H6) |

## 8. Estado actual (04/12/2026, 16:30)

| Pila | Archivos de prueba | Pruebas definidas | Observaciones |
|---|---|---|---|
| Backend (Jest) | 33 | 303 | Ejecución del 04/12 sobre `main` (`c2c80dc`) en un entorno aislado: 240 pruebas aprobadas (20 archivos). Las 63 restantes, en 13 archivos (incluido el nuevo `auth-totp.test.js`), usan `mongodb-memory-server`, que necesita descargar un binario de MongoDB y no pudo hacerlo en ese entorno: deben confirmarse con el resultado de la integración continua o en una máquina con internet. `npm ci` ya funciona (D-03). |
| Frontend (Vitest) | 23 | 252 aprobadas y 4 pendientes (256) | Ejecución del 04/12 sobre `main` (`98c8fe1`), sin fallos. D-01 y D-02 se corrigieron; las 4 pruebas pendientes (`it.todo`) corresponden a la expiración de reseñas (D-05). |
| E2E (Playwright) | 1 | 4 escenarios | Definidos en `e2e/ratem.pw.ts`; no se ejecutaron en el entorno aislado. |

> **Completar antes de entregar:** pegar aquí una captura de la última ejecución verde de la integración continua (pestaña *Actions* de cada repositorio) y del reporte de cobertura de Jest, que se publica como artefacto `cobertura-jest`.

## 9. Cómo ejecutar las pruebas

```bash
# Backend (ratem-backend)
npm install
npm test                      # Jest con reporte de cobertura (carpeta coverage/)
npx jest tests/auth-login.test.js   # un solo archivo

# Frontend (Frontend)
npm install
npx vitest run                # todas las pruebas
npx vitest run src/__tests__/RM-108-filtro-modismos-mexicanos.spec.ts   # un solo archivo
```

Cobertura del frontend (opcional): `npm i -D @vitest/coverage-v8` y luego `npx vitest run --coverage`.

## 10. Evidencias

Para cada ejecución se guarda: captura de la terminal con el resumen (`Test Suites`, `Tests`), el reporte `coverage/index.html` del backend y los casos funcionales con su resultado en [Casos-de-prueba.md](./Casos-de-prueba.md). Los defectos encontrados se registran en [Registro-de-defectos.md](./Registro-de-defectos.md) y como tareas de tipo *Bug* en Jira.

## 11. Riesgos de las pruebas

| Riesgo | Mitigación |
|---|---|
| La verificación de identidad depende de un proveedor externo (Didit) | Se prueba con proveedor simulado; el servicio es intercambiable (`KYC_PROVIDER`) |
| La geolocalización es difícil de probar de forma automática | Escenarios simulados (ambos en el lugar, sin señal, lejos, tarde) y confirmación manual como alternativa |
| Pocos usuarios reales para validar reseñas y rachas | Datos de ejemplo y piloto cerrado en el Sprint 6 |
| Las pruebas con base en memoria dependen de descargar un binario | La integración continua de GitHub (Ubuntu con internet) las ejecuta; en entornos sin acceso a `fastdl.mongodb.org` deben correrse en otra máquina |