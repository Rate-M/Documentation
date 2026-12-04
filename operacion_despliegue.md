# Operación, integración continua y despliegue

> **Proyecto:** Rate&Rated · **Producción:** <https://rateandrated.com>
> **Versión analizada:** Frontend `98c8fe1` y `ratem-backend` `c2c80dc` (4 de diciembre de 2026).
> El despliegue y la infraestructura son responsabilidad de otra parte del equipo; este documento **describe lo que está en los repositorios** y señala lo que debe confirmar quien administra el servidor.

---

## 1. Entornos

| Entorno | Frontend | Backend | Base de datos |
|---|---|---|---|
| Desarrollo | `npm run dev` (Vite, puerto 5173) | `npm run dev` (nodemon, puerto 3000) | MongoDB Atlas (cadena de conexión propia) |
| Pruebas automáticas | Vitest con jsdom; Playwright con servidor de pruebas | Jest con `mongodb-memory-server` | Base en memoria |
| Producción | Archivos estáticos compilados | Proceso Node administrado por `systemd` (`rateandrated.service`) | MongoDB Atlas |

**Dominio y certificados:** `rateandrated.com`, con DNS y HTTPS en Cloudflare. El servidor está en DigitalOcean.

## 2. Variables de entorno

Los dos repositorios incluyen un archivo `.env.example`. **Nunca** se suben valores reales.

### 2.1 Backend (`.env`)

| Variable | Uso |
|---|---|
| `PORT` | Puerto de la API (3000 por defecto) |
| `CLIENT_URL` | Origen permitido por CORS y base de los enlaces de los correos; en producción debe ser HTTPS |
| `MONGODB_URI` | Cadena de conexión de MongoDB Atlas |
| `JWT_SECRET` | Clave de firma de los tokens |
| `JWT_EXPIRES_IN` | Vigencia del token |
| `TOTP_ENCRYPTION_KEY` | Clave que cifra los secretos del autenticador; si se omite se deriva de `JWT_SECRET` |

En producción también se requieren `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS` y `MAIL_FROM` (la API se niega a iniciar sin ellas), la clave de Google Places, `KYC_PROVIDER` con las credenciales del proveedor de verificación y `FRONTEND_HTTPS_ORIGIN` si el frontend se sirve desde otro origen.

> **Para confirmar con quien administra el servidor:** cuáles de esas variables están definidas en el servidor y dónde se guardan los secretos.

### 2.2 Frontend

| Variable | Desarrollo | Producción |
|---|---|---|
| `VITE_API_URL` | `http://localhost:3000/api` | `/api` (mismo dominio, vía proxy) |
| `VITE_USE_MOCKS` | `false` (`true` activa el modo demostración sin servidor) | No se usa |

---

## 3. Instalación y ejecución local

```bash
# Backend
git clone https://github.com/Rate-M/ratem-backend.git
cd ratem-backend
cp .env.example .env        # completa MONGODB_URI y JWT_SECRET
npm ci
npm run dev                 # http://localhost:3000/api/health

# Frontend
git clone https://github.com/Rate-M/Frontend.git
cd Frontend
cp .env.example .env
npm ci
npm run dev                 # http://localhost:5173
```

Requisitos: Node.js 22.18 o superior (22) o 24.12 o superior; la integración continua usa Node 24.

### 3.1 Comandos disponibles

| Repositorio | Comando | Qué hace |
|---|---|---|
| Backend | `npm test` | Jest con cobertura (carpeta `coverage/`) |
| Backend | `npm run lint` | ESLint |
| Frontend | `npm test` | Vitest (una sola ejecución) |
| Frontend | `npm run test:e2e` | Playwright (escenarios de `e2e/ratem.pw.ts`) |
| Frontend | `npm run build` | Revisión de tipos y compilación a `dist/` |
| Frontend | `npm run lint` | ESLint y revisión de formato |

---

## 4. Integración continua y despliegue continuo (GitHub Actions)

Los dos repositorios tienen un flujo `CI` (`.github/workflows/ci.yml`) que se ejecuta en cada `push`, en cada `pull request` y de forma manual (`workflow_dispatch`).

```mermaid
flowchart LR
  A[push o pull request] --> B[Instalar con npm ci<br/>Node 24]
  B --> C[Pruebas]
  C --> D{Frontend?}
  D -->|sí| E[Compilar con npm run build]
  D -->|no| F[Subir cobertura de Jest]
  E --> G{Rama main?}
  F --> G
  G -->|sí| H[Desplegar por SSH]
  G -->|no| I[Fin]
  H --> J[Verificar y, si falla, revertir]
```

| Paso | Frontend | Backend |
|---|---|---|
| Instalación | `npm ci` | `npm ci` |
| Pruebas | `npm test` (Vitest) | `npm test -- --runInBand` (Jest) |
| Compilación | `npm run build` | No aplica |
| Evidencia | Registro de la ejecución en *Actions* | Artefacto `cobertura-jest` con el reporte de cobertura |
| Despliegue | Solo en `push` a `main` o ejecución manual | Solo en `push` a `main` o ejecución manual |

> **Observación para el equipo:** el flujo **no ejecuta** los escenarios E2E de Playwright ni el comando `lint`. Añadirlos al flujo daría más evidencia para la rúbrica de la Unidad 4.

### 4.1 Despliegue

El despliegue usa una clave SSH guardada como secreto del repositorio y dos variables (`DEPLOY_HOST` y `DEPLOY_HOST_KEY`, esta última para fijar la huella del servidor). El servidor solo acepta el comando `deploy <SHA de 40 caracteres>`; cualquier otro se rechaza.

El script `scripts/deploy/deploy-production.sh` (en el repositorio del backend) hace lo siguiente:

1. **Bloqueo:** toma un candado para que no haya dos despliegues a la vez.
2. **Comprobación de versión:** si `main` ya tiene un commit más nuevo que el solicitado, omite la ejecución.
3. **Comprobación de historial:** exige que producción no tenga commits fuera de `main`.
4. **Frontend:** recibe el `dist/` empaquetado, verifica que contenga `index.html` y `assets/` y que solo haya archivos y carpetas normales, instala primero los recursos (para que los clientes con la versión anterior no se rompan) y al final reemplaza `index.html`. Después descarga la página pública y compara; si no coincide, **restaura el `index.html` anterior**.
5. **Backend:** si cambiaron `package.json` o `package-lock.json`, instala las dependencias de producción en una carpeta temporal (`npm ci --omit=dev`) y las intercambia; luego reinicia `rateandrated.service` y consulta `https://rateandrated.com/api/health`. Si falla cualquier paso, **vuelve al commit anterior y a las dependencias previas** y reinicia el servicio.

> **Reversión:** las dos rutas (frontend y backend) se revierten solas cuando la verificación falla; no hace falta intervención manual.

---

## 5. Registro (*logging*) y monitoreo

### 5.1 Qué se registra hoy

| Evento | Formato | Contenido |
|---|---|---|
| Cada petición HTTP | JSON, una línea por petición (`morgan`) | `timestamp`, `event: "http_request"`, `method`, `route` (la ruta, sin parámetros), `status`, `durationMs` |
| Errores 5xx | JSON, por `console.error` | `timestamp`, `event: "http_error"`, `status`, tipo de error |
| Tarea de la racha | Texto | Resultado de cada ejecución nocturna |

El registro **no incluye** cuerpos de petición, tokens, correos ni direcciones IP: solo la ruta, el método, el estado y la duración. Esto evita guardar datos personales en los logs.

### 5.2 Cómo consultarlos en el servidor

Como el backend corre bajo `systemd`, los logs se leen con `journalctl`:

```bash
journalctl -u rateandrated.service -f                  # en vivo
journalctl -u rateandrated.service --since "1 hour ago"
journalctl -u rateandrated.service | grep '"event":"http_error"'
```

> **Para confirmar con quien administra el servidor:** el nombre del servicio (`rateandrated.service` aparece en el script de despliegue) y el tiempo de retención de `journald`.

### 5.3 Verificación de estado

`GET /api/health` responde `{"status":"ok"}`. El despliegue ya lo usa; también sirve para un monitor externo gratuito (por ejemplo, UptimeRobot) que avise por correo si deja de responder.

### 5.4 Qué falta para un monitoreo completo

- Alertas ante errores 5xx o caída del servicio.
- Métricas (latencia por ruta, uso de memoria); los registros ya traen `durationMs` y se pueden agregar con una herramienta externa.
- Seguimiento de errores del frontend.

Estos puntos **no están implementados**; con el registro actual y el *health check* se cumple un nivel básico de la rúbrica.

---

## 6. Base de datos (MongoDB Atlas)

- **Conexión:** `MONGODB_URI` en el entorno del servidor; en Atlas se debe permitir la IP del servidor.
- **Índices:** los esquemas de Mongoose declaran sus índices (únicos en correo, en invitaciones de Soporte y en pares de *swipes*; geoespacial en perfiles y lugares; de expiración en invitaciones de Soporte y caché de búsquedas).
- **Expiración automática:** las invitaciones de Soporte y la caché de lugares (30 días) se eliminan solas mediante índices TTL.
- **Respaldos:** Atlas ofrece respaldos según el plan contratado. **Pendiente de confirmar** qué plan tiene el proyecto y la frecuencia de respaldo.

---

## 7. Lista de verificación después de un despliegue

| Paso | Cómo | Resultado esperado |
|---|---|---|
| 1 | Abrir <https://rateandrated.com> | La página de inicio carga con el candado de HTTPS |
| 2 | `GET /api/health` | `{"status":"ok"}` |
| 3 | Abrir `/login` y `/registro` | Ambas pantallas cargan |
| 4 | Iniciar sesión con una cuenta de prueba | Redirección a la pantalla correspondiente |
| 5 | Revisar las cabeceras de seguridad | Presentes `Strict-Transport-Security`, `X-Content-Type-Options` y similares (las aplica `helmet`) |
| 6 | Revisar el registro del servicio | Sin eventos `http_error` nuevos |
| 7 | Si el equipo lo usa: activar y probar Google Authenticator con un teléfono | El segundo paso aparece en el login |

---

## 8. Solución de problemas frecuentes

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| El backend no arranca y muestra `uri undefined` | `.env` vacío o sin `MONGODB_URI` | Copiar `.env.example` a `.env` y completarlo |
| El frontend carga pero todo falla con 404 en `/api` | `VITE_API_URL` apunta a otro lugar o falta el proxy | Revisar la variable y la configuración del proxy |
| No llegan los correos | Variables SMTP sin definir | Definir `SMTP_*` y `MAIL_FROM`; fuera de producción se usa una cuenta temporal de pruebas |
| `npm ci` falla | Archivo de bloqueo desincronizado | En el estado actual de `main` funciona; si falla, revisar que `package-lock.json` esté en el commit |
| Las pruebas del backend fallan por la descarga de MongoDB | Sin acceso a internet para bajar el binario | Ejecutar en una máquina con internet o con la integración continua |
| Error al iniciar sesión tras activar el autenticador | El código de 6 dígitos se reutilizó o el reloj del teléfono está desfasado | Esperar al siguiente código o usar un código de recuperación |