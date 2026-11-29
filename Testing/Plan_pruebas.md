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
| Regresión | Repetir toda la batería antes de cada merge a `main` | `npm test` / `npx vitest run` | Local y, cuando exista, CI |

**Pruebas end-to-end (E2E).** Los recorridos completos de usuario se ejecutan de forma manual con los casos funcionales. La automatización con una herramienta de navegador (Playwright o Cypress) queda registrada como mejora futura.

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

## 8. Estado actual (28/11/2026)

| Pila | Archivos de prueba | Pruebas definidas | Observaciones |
|---|---|---|---|
| Backend (Jest) | 26 | 276 | En la ejecución del 28/11 en un entorno aislado pasaron 229 pruebas (19 archivos). Las 47 restantes, en 7 archivos, usan `mongodb-memory-server`, que necesita descargar un binario de MongoDB: deben confirmarse en una máquina con internet. |
| Frontend (Vitest) | 20 | 246 aprobadas, 2 fallos esperados y 4 pendientes | Los 2 *fallos esperados* y las 4 pruebas pendientes corresponden a defectos y funciones aún no implementadas (ver defectos D-01, D-02, D-05) |

> **Completar antes de entregar:** pegar aquí el resultado de `npm test` (backend) y `npx vitest run` (frontend) ejecutados por el equipo, con fecha y captura.

## 9. Cómo ejecutar las pruebas

```bash
# Backend (ratem-backend)
npm install
npm test                     
npx jest tests/auth-login.test.js   

# Frontend (Frontend)
npm install
npx vitest run               
npx vitest run src/__tests__/RM-108-filtro-modismos-mexicanos.spec.ts   #ejemplo de un solo archivo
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
| Las pruebas con base en memoria dependen de descargar un binario | Documentar el requisito y dejar fijada la versión de MongoDB en CI cuando se implemente |