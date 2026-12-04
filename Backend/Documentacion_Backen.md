# Rate&Rated (antes RateM Dating) · Documentación del Backend

Documentación del backend de **RateM Dating**, una aplicación web de citas con verificación de identidad y reseñas mutuas. Este archivo vive en el repositorio **Documentation** de la organización de GitHub **Rate-M** y se complementa con el archivo `.md` del frontend.

> **Cambio de nombre y estado:** el proyecto, antes llamado **RateM Dating**, ahora se llama **Rate&Rated** (<https://rateandrated.com>). Este documento se actualizó el 4 de diciembre de 2026 contra el código de `main`; las secciones 1 a 8 conservan el diseño de la Unidad 1 y las posteriores describen lo implementado.

**Asignatura:** Formulación de Proyectos de Tecnología · **Grado y sección:** 7 B · **Profesor:** Jesús Del Toro Robledo
**Metodología:** Scrum
**Equipo:** Nidia Elizabeth Ruiz Barraza · Ángel Gabriel Tovar Campirano · Natalia Cabral Veliz · Mario Antonio Portillo Romero
**Stack del backend:** Node.js 22/24 · Express 5 · MongoDB Atlas (Mongoose 9) · Socket.io · JWT + TOTP · bcrypt · Jest + Supertest

## Organización y repositorios

El proyecto se aloja en la organización de GitHub [Rate-M](https://github.com/Rate-M), que agrupa tres repositorios:

| Repositorio | Contenido | Enlace |
|---|---|---|
| `ratem-backend` | Código del backend: API REST, WebSockets, modelos y servicios externos | https://github.com/Rate-M/ratem-backend.git |
| `Frontend` | Código del frontend: aplicación Vue 3 | https://github.com/Rate-M/Frontend.git |
| `Documentation` | Documentación del proyecto: un archivo `.md` para el backend (este) y otro para el frontend | https://github.com/Rate-M/Documentation.git |

## Contenido

1. [Visión del producto](#1-visión-del-producto)
2. [Metodología de desarrollo: Scrum](#2-metodología-de-desarrollo-scrum)
3. [Requisitos](#3-requisitos)
4. [Análisis de riesgos](#4-análisis-de-riesgos)
5. [Planificación](#5-planificación)
6. [Diseño de la solución](#6-diseño-de-la-solución)
7. [Control de versiones](#7-control-de-versiones)
8. [Diagramas](#8-diagramas)
9. [Diccionario de datos](#9-diccionario-de-datos)
10. [Endpoints](#10-endpoints)
11. [Guía del backend](#11-guía-del-backend)
12. [Verificación de identidad manual](#12-verificación-de-identidad-manual)
13. [Seguridad](#13-seguridad)
14. [Pruebas](#14-pruebas)
15. [Operación y despliegue](#15-operación-y-despliegue)
16. [Estado del MVP](#16-estado-del-mvp-4-de-diciembre-de-2026)

---

## 1. Visión del producto

### 1.1 Problemática

Las aplicaciones de citas actuales generan matches con base en fotos e información autodeclarada, sin un mecanismo que valide esa información ni el comportamiento real de la persona en un encuentro presencial. Esto produce cuatro problemas:

1. **Asimetría de información:** el usuario no sabe cómo se ha comportado la otra persona en citas anteriores.
2. **Perfiles falsos y catfishing:** la falta de verificación robusta permite la suplantación de identidad, el fraude y el acoso.
3. **Ausencia de consecuencias por mal comportamiento:** las conductas problemáticas no afectan la reputación del usuario.
4. **Falta de confianza:** la inseguridad en el primer encuentro es una barrera para el uso de estas plataformas.

La problemática se respalda con datos: 8.6 millones de mexicanos buscan pareja mediante aplicaciones de citas, el 41.9 % de quienes no las usan señala la inseguridad como razón principal (The Competitive Intelligence Unit, 2026), y los fraudes en estas aplicaciones crecieron 27 % en México durante 2025 (Sumsub, citado en El CEO, 2026).

### 1.2 Justificación

Un sistema con verificación de identidad obligatoria, interacción sostenida previa a la cita y reseñas mutuas posteriores reduce la asimetría de información, incentiva comportamientos responsables mediante reputación pública y aumenta la confianza del usuario. El proyecto traslada a las citas presenciales el modelo de calificaciones mutuas que ya usan Uber, Airbnb y Mercado Libre, con la condición de que solo se pueda reseñar un encuentro confirmado.

### 1.3 Objetivo general

Desarrollar, en un plazo de 12 semanas, una aplicación web de citas que incorpore verificación de identidad obligatoria, confirmación de encuentros por geolocalización y un sistema de reseñas mutuas post-cita, con el fin de reducir la asimetría de información entre usuarios y aumentar la confianza y seguridad al concretar encuentros presenciales.

### 1.4 Objetivos específicos

Cada objetivo corresponde a una épica del Product Backlog y se cumple cuando todas sus historias cumplen la Definition of Done.

| # | Objetivo específico (épica) |
|---|---|
| 1 | Autenticación (con segundo factor opcional) y verificación de identidad manual por el equipo de Soporte (documento oficial y selfie) |
| 2 | Perfiles de usuario con historial de reseñas y calificación promedio |
| 3 | Match solo cuando existe interés mutuo |
| 4 | Mensajería en tiempo real (WebSockets) entre usuarios con match |
| 5 | Racha de días consecutivos con mensajes, que desbloquea la invitación a cita |
| 6 | Mapa de lugares para citas con Google Places y lugares de la comunidad moderados |
| 7 | Invitación y confirmación de cita por geolocalización, con alternativa manual |
| 8 | Reseñas mutuas, publicadas solo cuando ambas partes califican |
| 9 | Moderación de contenido (diccionario de palabras, reportes y panel de Soporte) |
| 10 | Documentación legal conforme a la LFPDPPP |

### 1.5 Alcances

| Tipo de usuario | Descripción | Funciones principales |
|---|---|---|
| Visitante | Persona sin cuenta o sin verificar | Consultar aviso de privacidad y términos, registrarse e iniciar sesión |
| Usuario verificado | Persona mayor de edad con identidad aprobada | Perfil, match, chat, racha, mapa, invitaciones, confirmación de cita, reseñas y reportes |
| Moderador | Integrante del equipo con permisos de revisión | Aprobar lugares, revisar reseñas reportadas y ocultar contenido |

**Plazo:** 12 semanas (6 sprints de 2 semanas), del 28 de septiembre al 18 de diciembre de 2026, precedidas por un Sprint 0 de planeación (14 al 25 de septiembre). El MVP se entrega al cierre del Sprint 5 (4 de diciembre de 2026).

**Fuera del alcance:** aplicaciones móviles nativas, pagos y funciones premium, videollamadas o audio en el chat, notificaciones push nativas, recomendación de perfiles con inteligencia artificial y soporte multilenguaje.

### 1.6 Limitaciones

Tiempo de desarrollo definido; presupuesto nulo (APIs externas en planes gratuitos o de prueba); equipo reducido con roles compartidos; primera experiencia del equipo con Express y MongoDB en un proyecto completo; falta de asesoría legal especializada; acceso restringido a proveedores de verificación; pruebas de geolocalización limitadas a simulaciones; ausencia de una base de usuarios reales; y dependencia de documentación externa de las APIs de terceros.

### 1.7 Producto mínimo viable (MVP)

El MVP es la versión más pequeña que permite validar la propuesta de valor: que dos personas verificadas puedan conocerse, tener una cita confirmada y dejarse una reseña confiable. Suma **108 de 130 puntos (29 historias)** y se priorizó con el método MoSCoW.

| Prioridad | Puntos | Entrega |
|---|---|---|
| Must have (22 historias) | 91 | MVP, Sprints 1 a 5 |
| Should have (7 historias) | 17 | MVP, Sprints 1 a 5 |
| Could have (6 historias) | 22 | Post-MVP, Sprint 6 |
| Won't have | — | Versiones futuras (sección 1.5) |

Flujo que valida el MVP: registro y aceptación del aviso de privacidad → verificación de identidad → perfil → descubrimiento y match → chat en tiempo real → racha cumplida → invitación a un lugar del mapa → confirmación de la cita por GPS o manual → reseñas mutuas publicadas.

---

## 2. Metodología de desarrollo: Scrum

Scrum organiza el desarrollo en sprints de 2 semanas que entregan un incremento funcional, priorizado según el valor para el usuario. La documentación es incremental: el Product Backlog se refina de forma continua y la documentación técnica se genera conforme existen los módulos. El backlog y los sprints se gestionan en Jira.

**Justificación.** Se eligió Scrum frente a Cascada y Kanban porque combina iteraciones de duración fija (necesarias para el plazo académico), priorización continua del backlog (necesaria por la dependencia de APIs externas cuyo costo y disponibilidad no son seguros) y eventos de inspección que generan evidencia en cada sprint.

### 2.1 Equipo y roles

| Rol | Integrante | Suplente |
|---|---|---|
| Product Owner | Nidia Elizabeth Ruiz Barraza | Ángel Gabriel Tovar Campirano |
| Scrum Master | Nidia Elizabeth Ruiz Barraza | Product Owner |
| Dev Backend | Nidia Elizabeth Ruiz Barraza | Mario Antonio Portillo Romero |
| Dev Frontend | Ángel Gabriel Tovar Campirano | Natalia Cabral Veliz |
| QA / Documentación | Ángel Gabriel Tovar Campirano | Nidia Elizabeth Ruiz Barraza |

### 2.2 Eventos y artefactos

| Evento | Descripción |
|---|---|
| Sprint | Ciclo de 2 semanas; 6 sprints en total |
| Sprint Planning | Se selecciona el Sprint Backlog y se define el objetivo del sprint |
| Daily Scrum | Reunión diaria de máximo 15 minutos |
| Sprint Review | Presentación del incremento al Product Owner, con capturas de pantalla |
| Sprint Retrospective | Qué salió bien, qué mejorar y acciones para el siguiente sprint |
| Backlog Refinement | Detalle y estimación de las historias de los siguientes sprints |

**Artefactos:** Product Backlog, Sprint Backlog, Incremento (que cumple la Definition of Done) y Burndown chart.

**Estimación:** puntos de historia con escala de Fibonacci (1, 2, 3, 5, 8). Velocidad inicial estimada de 20 a 25 puntos por sprint; 1 punto ≈ 4 horas de trabajo.

---

## 3. Requisitos

### 3.1 Requisitos funcionales

| ID | Requisito | Historias |
|---|---|---|
| RF-01 | Registro, inicio de sesión y recuperación de contraseña | US-01 a US-03 |
| RF-02 | Verificación de identidad y mayoría de edad antes de activar la cuenta | US-04 a US-06 |
| RF-03 | Crear, editar y consultar perfiles con reputación | US-07 a US-09 |
| RF-04 | Generar un match solo con interés mutuo | US-10 a US-12 |
| RF-05 | Mensajería en tiempo real entre usuarios con match | US-13 a US-15 |
| RF-06 | Contar la racha diaria y desbloquear la invitación al alcanzar el umbral | US-16 a US-18 |
| RF-07 | Mostrar lugares para citas y permitir proponer nuevos | US-19 a US-21 |
| RF-08 | Gestionar invitaciones y confirmar la cita por geolocalización o de forma manual | US-22 a US-25 |
| RF-09 | Reseñas mutuas publicadas solo cuando ambas partes califiquen | US-26 a US-28 |
| RF-10 | Moderar reseñas y lugares de forma automática y manual | US-29 a US-32 |
| RF-11 | Registrar consentimientos y atender solicitudes ARCO | US-33 a US-35 |

### 3.2 Requisitos no funcionales

| ID | Categoría | Requisito |
|---|---|---|
| RNF-01 | Seguridad | Contraseñas con bcrypt (factor 10 o mayor) y sesión JWT con expiración de 24 h |
| RNF-02 | Seguridad | HTTPS y límite de 5 intentos por minuto por IP en autenticación (el sexto responde 429) |
| RNF-03 | Privacidad | Las fotos del documento y de la selfie se guardan solo de forma temporal para la revisión de Soporte y se eliminan automáticamente (TTL); después solo permanece el veredicto |
| RNF-04 | Privacidad | La ubicación solo se solicita dentro de la ventana de la cita y no se guarda historial |
| RNF-05 | Legal | Cumplimiento de la LFPDPPP: aviso, consentimientos separados y revocables, derechos ARCO |
| RNF-06 | Rendimiento | API con respuesta menor a 500 ms (percentil 95) con 50 usuarios concurrentes |
| RNF-07 | Rendimiento | Mensajes del chat entregados en menos de 1 segundo |
| RNF-08 | Usabilidad | Un usuario nuevo completa registro y perfil en menos de 5 minutos |
| RNF-09 | Compatibilidad | Responsiva desde 360 px; últimas dos versiones de Chrome, Edge, Firefox y Safari |
| RNF-10 | Accesibilidad | Contraste WCAG 2.1 AA y navegación con teclado (Lighthouse ≥ 90) |
| RNF-11 | Disponibilidad | 99 % en el ambiente de pruebas durante los Sprint Reviews |
| RNF-12 | Mantenibilidad | Código sin errores de linter y cobertura de pruebas del backend de al menos 70 % |

### 3.3 Product Backlog

El backlog tiene **130 puntos de historia en 35 historias**, organizadas en 10 épicas, y se gestiona en Jira. Las historias siguen el formato «Como [rol], quiero [acción], para [beneficio]» y sus criterios de aceptación están en el documento de proyecto de la Unidad 1.

| Épica | Historias | Puntos |
|---|---|---|
| 1. Autenticación y verificación de identidad | US-01 a US-06 | 20 |
| 2. Perfiles de usuario | US-07 a US-09 | 10 |
| 3. Match | US-10 a US-12 | 10 |
| 4. Mensajería | US-13 a US-15 | 13 |
| 5. Racha (streak) | US-16 a US-18 | 9 |
| 6. Mapa de lugares para citas | US-19 a US-21 | 16 |
| 7. Invitación y confirmación de cita | US-22 a US-25 | 19 |
| 8. Reseñas mutuas | US-26 a US-28 | 10 |
| 9. Moderación de contenido | US-29 a US-32 | 15 |
| 10. Documentación legal | US-33 a US-35 | 8 |

### 3.4 Definition of Done

Una historia se considera terminada únicamente cuando cumple todos los criterios siguientes:

1. El código está en el repositorio: rama integrada a `main` mediante pull request validado por el owner del repositorio (la Unidad 1 preveía una rama `develop`; el flujo vigente se describe en la sección 7.3).
2. Cumple los criterios de aceptación y fue validada por el Product Owner.
3. Cuenta con pruebas automatizadas que pasan correctamente.
4. No introduce errores en funcionalidades existentes (pruebas de regresión).
5. Los endpoints nuevos están documentados (ruta, método, parámetros, respuestas).
6. Los cambios al modelo de datos están reflejados en la documentación técnica.
7. El código sigue las convenciones del proyecto (linter sin errores).
8. La funcionalidad está desplegada en el ambiente de pruebas.
9. Si maneja datos personales, sensibles o de ubicación, se verificó el cumplimiento del aviso de privacidad y los consentimientos.

---

## 4. Análisis de riesgos

Los riesgos se evaluaron con una escala de 1 a 5 para probabilidad (P) e impacto (I); el nivel es P × I. La matriz completa de 19 riesgos se entrega en el archivo *Pronóstico de riesgos.xlsx*. Los de nivel alto o extremo son:

| ID | Riesgo | P | I | Nivel | Mitigación principal |
|---|---|---|---|---|---|
| R-02 | Curva de aprendizaje (Express, MongoDB, Socket.io) | 4 | 5 | 20 Extremo | Semana de capacitación y spike antes del Sprint 1; plantilla base del proyecto |
| R-12 | Proveedor de verificación inaccesible por costo | 4 | 5 | 20 Extremo | **Mitigado:** se eliminó la dependencia; la verificación es manual desde el panel de Soporte |
| R-14 | Falla o imposibilidad de probar la geolocalización | 4 | 4 | 16 Extremo | Radio y ventana configurables; pruebas simuladas y con 2 teléfonos; confirmación manual |
| R-18 | Subestimación del esfuerzo de las historias | 4 | 4 | 16 Extremo | Medir la velocidad real desde el Sprint 1; proteger el MVP |
| R-16 | Incumplimiento de la LFPDPPP por falta de asesoría | 3 | 5 | 15 Alto | Aviso basado en el texto vigente y revisión docente; consentimientos separados |
| R-17 | Sin usuarios reales para validar reseñas y rachas | 5 | 3 | 15 Alto | Seeders y piloto cerrado en el Sprint 6 |
| R-05 | Retraso por otras responsabilidades | 4 | 3 | 12 Alto | Velocidad conservadora; el Sprint 6 funciona como margen |
| R-07 | Fallos al implementar APIs externas | 3 | 4 | 12 Alto | Servicio aislado por API con interfaz común y mocks |
| R-01 | Abandono de un integrante | 2 | 5 | 10 Alto | Revisión cruzada y programación en pares |
| R-08 | Fallos de seguridad y filtración de información | 2 | 5 | 10 Alto | bcrypt, JWT, HTTPS, validación de entradas, rate limiting y credenciales fuera del repositorio |

---

## 5. Planificación

### 5.1 Planificación de sprints

| Sprint | Objetivo | Historias | Puntos | Fechas |
|---|---|---|---|---|
| Sprint 0 | Planeación: documento de proyecto, backlog, riesgos, wireframes y repositorio | — | — | 14/09 al 25/09/2026 |
| Sprint 1 | Cimientos: autenticación, perfil y base legal | US-33, 01, 02, 03, 34, 07, 08 | 19 | 28/09 al 09/10/2026 |
| Sprint 2 | Verificación de identidad y perfil público | US-04, 05, 06, 09, 35 | 19 | 12/10 al 23/10/2026 |
| Sprint 3 | Match y mensajería | US-10 a US-15 | 23 | 26/10 al 06/11/2026 |
| Sprint 4 | Racha, mapa de lugares e invitación | US-16, 17, 18, 19, 22 | 22 | 09/11 al 20/11/2026 |
| Sprint 5 | Confirmación de cita y reseñas (cierre del MVP) | US-23, 24, 25, 26, 27, 29 | 25 | 23/11 al 04/12/2026 |
| Sprint 6 | Comunidad y moderación avanzada (post-MVP) | US-20, 21, 28, 30, 31, 32 | 22 | 07/12 al 18/12/2026 |

El viernes 20 de noviembre de 2026 es feriado (Revolución Mexicana), por lo que la capacidad del Sprint 4 se ajustó a 22 puntos.

### 5.2 Hitos verificables

| Hito | Fecha | Criterio de verificación |
|---|---|---|
| H0 – Planeación aprobada | 25/09/2026 | Documento de proyecto entregado y evaluado |
| H1 – Acceso seguro | 09/10/2026 | Un usuario se registra, acepta el aviso, inicia sesión y crea su perfil |
| H2 – Identidad verificada | 23/10/2026 | Un menor de edad es rechazado y uno válido queda aprobado |
| H3 – Comunicación en tiempo real | 06/11/2026 | Dos usuarios hacen match y chatean desde dos navegadores |
| H4 – Invitación a cita | 20/11/2026 | Tras cumplir la racha se habilita el botón y se envía una invitación |
| H5 – MVP completo | 04/12/2026 | Recorrido completo del flujo del MVP en el Sprint Review |
| H6 – Versión 1.0 | 18/12/2026 | Moderación completa, piloto con usuarios de prueba y documentación final |

---

## 6. Diseño de la solución

### 6.1 Arquitectura

Arquitectura cliente-servidor en tres capas (presentación, lógica de negocio y datos). El backend se organiza por módulos (`auth`, `users`, `matches`, `messages`, `streaks`, `places`, `dates`, `reviews`, `moderation`), cada uno con rutas, controladores, servicios y modelos. Las APIs externas (Google Places y el correo SMTP) se encapsulan en clientes propios dentro de su módulo para poder cambiarlas sin modificar el resto del sistema (mitigación de R-07 y R-19). La verificación de identidad no usa ningún servicio externo: la realiza el equipo de Soporte desde su panel. La estructura real del código está en la sección 11.3 y la arquitectura completa en `Arquitectura-y-modelo-de-datos.md`.

### 6.2 Tecnologías del backend

| Tecnología | Uso | Justificación |
|---|---|---|
| Node.js + Express | API REST | Mismo lenguaje que el frontend y modelo no bloqueante, necesario para el chat. Se descartó Laravel porque su soporte de WebSockets requiere servicios adicionales |
| MongoDB + Mongoose | Base de datos | Índices geoespaciales 2dsphere nativos y esquema flexible. Se descartó MySQL por sus consultas geoespaciales más limitadas |
| Socket.io | Chat en tiempo real | Comunicación bidireccional con reconexión automática y salas por match. Se descartó el polling HTTP por latencia |
| JWT + bcrypt | Autenticación | Sesiones sin estado compatibles con la API y con Socket.io |
| Panel de Soporte (propio) | Verificación de identidad | Un moderador compara documento y selfie, comprueba la mayoría de edad y registra la decisión; las fotos se guardan temporalmente en MongoDB y se eliminan solas. Sustituye al proveedor KYC previsto (sección 12) |
| Google Places API (New) | Mapa de lugares | Cliente propio en `src/modules/places/google-places.client.js`; la llave se toma de `GOOGLE_PLACES_API_KEY` y los resultados se guardan 30 días en MongoDB (`PlaceSearch`) para no exceder el plan gratuito |
| Diccionario de palabras (propio) | Filtro de lenguaje | Normaliza acentos, sustituciones tipo «leet» y repeticiones; se aplica a las reseñas y alimenta la cola de reportes. No se usa una API de moderación con IA |
| Jest + Supertest, ESLint | Pruebas y calidad | Exigidas por la Definition of Done |
| GitHub Actions + DigitalOcean + Cloudflare + MongoDB Atlas | Repositorio, integración y despliegue | CI en cada pull request y despliegue por SSH al hacer push a `main`; certificados y DNS en Cloudflare; base de datos en Atlas |
| Nodemailer (SMTP) · Multer | Correo y fotos | Correos de confirmación y recuperación; recepción de fotos de perfil (archivos en `uploads/profiles`) |
| otplib (TOTP) | Segundo factor | Google Authenticator opcional con códigos de recuperación |

---

## 7. Control de versiones

### 7.1 Justificación de la herramienta y la plataforma

**Git** se eligió porque es distribuido: cada integrante trabaja con una copia completa del historial y crea ramas en segundos, lo que permite una rama por tarea de Jira que se combina a `main` solo cuando cumple la Definition of Done. Se descartó Subversion por ser centralizado y no ofrecer pull requests para la revisión de código que exige la Definition of Done.

**GitHub** se eligió frente a GitLab y Bitbucket porque reúne en un solo lugar la revisión de código, la integración continua y la evidencia de participación, mientras que el backlog y los sprints se gestionan en Jira. Además es la plataforma que el equipo ya adoptó, lo que reduce el riesgo R-02. GitLab se descartó por la curva de aprendizaje adicional y Bitbucket porque el equipo ya trabajaba con GitHub y de la suite de Atlassian solo necesita Jira.

### 7.2 Estructura de repositorios

El proyecto se aloja en la organización de GitHub **Rate-M**, con tres repositorios (ver la tabla del inicio). El backend y el frontend están separados porque se despliegan en servicios distintos (servidores propios en DigitalOcean), tienen dependencias y pruebas independientes y reflejan la división de roles (Dev Backend y Dev Frontend). La documentación se mantiene en un repositorio propio. El punto de integración entre el código es el contrato de la API (sección 10), que se define antes de implementar cada historia (mitigación de R-04).

### 7.3 Flujo de trabajo

Se adopta **GitHub Flow**: una sola rama estable, `main`, y una rama de trabajo corta por cada tarea de Jira. A diferencia de lo previsto en la Unidad 1, el equipo no usa una rama `develop`. Se descartó Git Flow, que agrega ramas de integración, de release y de soporte, porque es excesivo para 6 sprints y 4 integrantes.

| Rama | Propósito | Se integra a | Ejemplo |
|---|---|---|---|
| `main` | Código estable. Única rama de larga duración; recibe el trabajo de cada tarea mediante pull request validado por el owner | — | `main` |
| `feature/*` | Una tarea de Jira (código `RM-#`) | `main` | `feature/RM-7-Formulario-de-registro-con-validación-en-Vue` |

**Nomenclatura.** La rama inicia con `feature/`, seguida del código que Jira asigna a la tarea (`RM-#`, donde `RM` es la clave del proyecto) y del título de la tarea con guiones en lugar de espacios.

**Convención de commits.** Cada commit lleva el código de la tarea de Jira seguido de su título, con el formato `RM-# Título de la tarea`, el mismo nombre que se usa en la rama. Cada vez que se avanza en la tarea se registra un commit con este formato, de modo que el historial se lea por tarea.

| Elemento | Formato | Ejemplo |
|---|---|---|
| Rama | `feature/RM-#-Título-de-la-tarea` | `feature/RM-7-Formulario-de-registro-con-validación-en-Vue` |
| Commit | `RM-# Título de la tarea` | `RM-7 Formulario de registro con validación en Vue` |

**Política de combinación.** `feature/*` → `main` con **merge**: pull request validado por el owner del repositorio, que realiza el merge (Definition of Done, punto 1); criterios de aceptación de la tarea validados y verificaciones automáticas en verde. Se conservan los commits de cada tarea y la gráfica de ramas como evidencia.

**Gestión de pull requests**

1. El autor abre el pull request hacia `main` desde su rama de trabajo, con el código y el título de la tarea (por ejemplo, `RM-7 Formulario de registro con validación en Vue`), y llena la plantilla del repositorio.
2. La descripción incluye la tarea de Jira, los cambios realizados, cómo probarlos y la lista de verificación de la Definition of Done.
3. El owner del repositorio revisa y valida el pull request; las conversaciones deben quedar resueltas antes de combinar.
4. Con su validación y las verificaciones en verde, el owner realiza el merge a `main`.
5. Cada pull request se mantiene pequeño (idealmente menos de 400 líneas modificadas), en línea con el límite de 8 puntos por historia.

Para evitar conflictos, antes de crear la rama se guardan los cambios pendientes, se actualiza `main` y se recuperan los cambios. No se reescribe el historial de `main` y no se permite el force push.

```bash
git stash
git pull origin main
git stash pop
git checkout -b feature/RM-7-Formulario-de-registro-con-validación-en-Vue
git add .
git commit -m "RM-7 Formulario de registro con validación en Vue"
git push origin feature/RM-7-Formulario-de-registro-con-validación-en-Vue
# abrir el pull request hacia main
```

**Versionado.** Semántico, con etiquetas anotadas en `main`: cada sprint incrementa la versión menor y la versión final es `v1.0.0`. Las etiquetas se crean en los repositorios de backend y frontend al cierre de cada sprint y coinciden con los hitos del cronograma.

| Etiqueta | Sprint | Cierre | Contenido |
|---|---|---|---|
| `v0.1.0` | 1 | 09/10/2026 | Registro, inicio de sesión, consentimientos y perfil (H1) |
| `v0.2.0` | 2 | 23/10/2026 | Verificación de identidad y perfil público (H2) |
| `v0.3.0` | 3 | 06/11/2026 | Match y chat en tiempo real (H3) |
| `v0.4.0` | 4 | 20/11/2026 | Racha, mapa e invitación (H4) |
| `v0.5.0` | 5 | 04/12/2026 | MVP completo (H5) |
| `v1.0.0` | 6 | 18/12/2026 | Moderación completa y documentación final (H6) |

**Gestión del trabajo en Jira.** Cada historia del Product Backlog y sus tareas técnicas se registran en Jira, que asigna a cada tarea un código `RM-#` (por ejemplo, `RM-7`). Ese código identifica la tarea en la rama, el commit y el pull request. Cada sprint se planifica en Jira y su tablero refleja los estados de Scrum:

| Columna del tablero | Significado |
|---|---|
| Product Backlog | Historias priorizadas y estimadas que aún no entran a un sprint |
| Sprint Backlog | Historias comprometidas en el Sprint Planning |
| En progreso | Tarea con rama de trabajo activa |
| En revisión | Pull request abierto y pendiente de validación del owner |
| Terminada | Historia que cumple los criterios de aceptación y la Definition of Done |

### 7.4 Configuración del entorno de versiones

**Parámetros iniciales de Git** (cada integrante):

```bash
git config --global user.name "Nombre Apellido"
git config --global user.email "correo@institucional.edu.mx"
git config --global init.defaultBranch main
git config --global pull.rebase true
git config --global core.editor "code --wait"
```

Cada repositorio incluye un archivo `.gitattributes` con la línea `* text=auto eol=lf` para normalizar los saltos de línea entre sistemas operativos.

**Control de accesos**

| Rol en el repositorio | Quién | Permisos |
|---|---|---|
| Administrador (owner) | Scrum Master | Validar los pull requests y realizar el merge a `main`; configurar el repositorio, la protección de ramas, los secretos y las integraciones de despliegue |
| Escritura | Demás integrantes | Crear ramas de trabajo, subir commits a ellas y abrir pull requests hacia `main` |
| Lectura | Docente | Consultar el código, el historial, los pull requests y el tablero |

Los tres repositorios de la organización Rate-M son privados durante el desarrollo. Todos los integrantes activan la verificación en dos pasos y se autentican con una llave SSH propia (ed25519) o con un token personal con permisos mínimos, nunca con su contraseña.

**Protección de la rama `main`**

| Regla | `main` |
|---|---|
| Requerir pull request antes de combinar | Sí |
| Aprobaciones requeridas | 1, la validación del owner del repositorio |
| Descartar aprobaciones al subir nuevos commits | Sí |
| Requerir resolución de conversaciones | Sí |
| Verificaciones automáticas obligatorias | Sí (ESLint, pruebas y compilación) |
| Requerir rama actualizada antes de combinar | Sí |
| Push directo | No |
| Force push y eliminación de la rama | No |
| Aplicar las reglas también a administradores | Sí |

**Archivos de exclusión** (`.gitignore` del repositorio `ratem-backend`):

```gitignore
# Dependencias
node_modules/

# Variables de entorno y credenciales
.env
.env.*
!.env.example

# Registros y cobertura de pruebas
logs/
*.log
coverage/

# Archivos generados y temporales
dist/
build/
.cache/
uploads/

# Sistema operativo y editor
.DS_Store
Thumbs.db
.idea/
.vscode/*
!.vscode/extensions.json
```

**Credenciales y llaves.** Ninguna credencial se sube al repositorio (mitigación de R-08). El repositorio incluye un archivo `.env.example` con los nombres de las variables y sin valores; los valores reales se guardan en el `.env` local de cada integrante (ignorado por Git), en los secretos de GitHub Actions y en el archivo de entorno del servidor de producción.

| Variable | Descripción |
|---|---|
| `PORT`, `NODE_ENV` | Puerto y ambiente de ejecución |
| `MONGODB_URI` | Cadena de conexión a MongoDB Atlas (con *replica set*, para las transacciones) |
| `JWT_SECRET`, `JWT_EXPIRES_IN` | Firma y expiración del token de sesión |
| `TOTP_ENCRYPTION_KEY` | Clave opcional para cifrar los secretos del autenticador; si se omite se deriva de `JWT_SECRET` |
| `CLIENT_URL`, `FRONTEND_HTTPS_ORIGIN` | Orígenes permitidos por CORS y base de los enlaces de los correos |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `MAIL_FROM` | Correo de confirmación y recuperación de contraseña (en producción son obligatorias) |
| `GOOGLE_PLACES_API_KEY` | Llave de Google Places para consultar lugares de citas |
| `PHOTON_SEARCH_URL` | Opcional. Servicio de búsqueda de direcciones (por defecto, Photon) |
| `STREAK_THRESHOLD_DAYS` | Opcional. Días de racha para desbloquear la invitación (3 a 5) |
| `REVIEW_PROHIBITED_TERMS` | Opcional. Términos adicionales del filtro de reseñas |

Las variables `BCRYPT_ROUNDS`, `CLOUDINARY_*`, `KYC_*` y `MODERATION_API_KEY` mencionadas en versiones anteriores ya no se utilizan. Se recomienda añadir `GOOGLE_PLACES_API_KEY` y las variables SMTP a `.env.example`, que hoy solo lista `PORT`, `CLIENT_URL`, `MONGODB_URI`, `JWT_SECRET`, `TOTP_ENCRYPTION_KEY` y `JWT_EXPIRES_IN`.

Si una credencial se publica por error, se revoca y se rota de inmediato, y se limpia el historial cuando es necesario. Dependabot está activo para las alertas de dependencias.

**Integración continua**

| Evento | Pasos del flujo |
|---|---|
| Pull request hacia `main` y push | Node 24: instalar dependencias (`npm ci`), ejecutar `npm test -- --runInBand` (Jest con cobertura) y subir la cobertura como artefacto. La integración continua no ejecuta ESLint ni las pruebas E2E |
| Push a `main` | Tras aprobar las pruebas, el flujo se conecta por SSH al servidor de DigitalOcean y ejecuta `scripts/deploy/deploy-production.sh` (con reversión automática si falla). Ver la sección 15 |

### 7.5 Evidencias del repositorio

| Evidencia | Qué demuestra | Dónde consultarla |
|---|---|---|
| Historial de commits | Commits pequeños, con el código de la tarea (`RM-#`) y de los cuatro integrantes | Pestaña Commits o `git log --oneline --graph` |
| Ramas por tarea | Una rama `feature/RM-#-*` por tarea de Jira, creada desde `main` | Pestaña Branches y gráfica de red (Insights → Network) |
| Pull requests cerrados | Validación del owner antes de combinar a `main` | Pestaña Pull requests (filtro: cerrados) |
| Protección de ramas | Reglas activas en `main` | Settings → Branches |
| Etiquetas de versión | Una versión por sprint (`v0.1.0` a `v1.0.0`) | Releases y Tags |
| Tablero de Jira | Seguimiento del Sprint Backlog por tarea y por sprint | Tablero del proyecto en Jira |
| Contribuciones | Participación de los cuatro integrantes | Insights → Contributors |
| Verificaciones automáticas | Pruebas con cobertura en cada pull request y push | Pestaña Actions |

---

## 8. Diagramas

El paquete reúne **29 diagramas UML** del diseño del sistema, elaborados a partir de los requisitos funcionales (RF-01 a RF-11) y las historias de usuario (US-01 a US-35). Representan el diseño propuesto: sus mensajes y componentes son conceptuales y no corresponden a rutas ni a código implementados. El paquete completo en PDF, con los diagramas en su tamaño original, está adjunto en el Drive del proyecto.

| Tipo | Cantidad | Diagramas incluidos |
|---|---|---|
| Casos de uso | 11 | Acceso y autenticación (RF-01); verificación de identidad (RF-02); gestión de perfiles (RF-03); descubrimiento y match (RF-04); mensajería (RF-05); rachas de conversación (RF-06); mapa y lugares (RF-07); invitaciones y citas (RF-08); reseñas mutuas (RF-09); moderación de contenido (RF-10); privacidad y derechos (RF-11) |
| Actividades | 5 | Registro y verificación; match, chat y racha; invitación y confirmación; reseñas y publicación conjunta; moderación y reportes |
| Clases | 3 | Relaciones entre las colecciones (17 en la implementación); usuarios, interacciones y mensajería (1/2); citas, reseñas y seguridad (2/2) |
| Componentes | 1 | Arquitectura lógica: aplicación web Vue 3, API Express, Socket.io, reglas de negocio, MongoDB y servicios externos |
| Despliegue | 1 | Navegador, hosting del frontend y del backend, MongoDB y servicios externos; concretado en DigitalOcean, con Cloudflare y MongoDB Atlas (el diagrama del diseño original debe actualizarse) |
| Estados | 3 | Verificación de identidad; invitación y cita; ciclo de vida de la reseña |
| Secuencia | 5 | Registro y verificación; descubrimiento, match y chat; racha diaria sin doble cómputo; invitación y confirmación de cita; reseñas mutuas y correcciones |

**Modelado de la base de datos.** Se optó por una base de datos NoSQL en MongoDB porque la aplicación está orientada a una red social, que requiere datos semiestructurados para manejarlos de forma óptima. Los tres diagramas de clases documentan sus colecciones (12 en el diseño y 17 en la implementación), y el detalle de campos, restricciones e índices está en la sección 9.

---

## 9. Diccionario de datos

Modelo de documentos en MongoDB Atlas (Mongoose 9) con **17 colecciones**, contrastado con el código de `ratem-backend` (`c2c80dc`, 4 de diciembre de 2026). **PK:** `_id` (ObjectId automático) en todas. **FK:** ObjectId con referencia a otra colección. **Req** = obligatorio; **Único** = índice único; **Def** = valor por defecto. Salvo indicación, todas las colecciones incluyen `createdAt` y `updatedAt` automáticos.

> **Cambios respecto al diseño de la Unidad 1** (12 colecciones): las citas se guardan en `DateInvitation` (antes `DateEvent`) y los check-ins en `DateCheckin`; el *match* usa `userA` y `userB` en lugar de `users` y `pairKey`; se añadieron `VerificationSession` y `VerificationArchive` (verificación manual por Soporte), `SupportInvitation`, `PlaceSearch` y `StreakJob`. Los criterios de reseña (`criteria`) y la etiqueta de moderación por mensaje (`Message.moderation`) no se implementaron.

### User

| Campo | Tipo | Restricciones y descripción |
|---|---|---|
| `email` | String | Req, Único, minúsculas |
| `passwordHash` | String | Req. Hash bcrypt |
| `emailVerified` | Boolean | Def: false |
| `emailVerificationTokenHash`, `emailVerificationExpires` | String, Date | Token de confirmación (hash) y su expiración (24 h) |
| `passwordResetTokenHash`, `passwordResetExpires` | String, Date | Token de recuperación (hash) y su expiración (1 h) |
| `verificationStatus` | String | Enum: pending, approved, rejected; Def: pending |
| `role` | String | Enum: user, moderator, admin; Def: user |
| `canInviteSupport` | Boolean | Def: false. Permite invitar a nuevas cuentas de Soporte |
| `mfaEnabled` | Boolean | Def: false. Autenticador activo |
| `mfaVersion`, `totpSecret`, `mfaLastStep`, `mfaRecovery`, `mfaSetupSecret`, `mfaSetupExpires` | — | Secreto TOTP cifrado, último paso aceptado (evita reutilizar un código), códigos de recuperación en hash y datos de configuración. Todos con `select: false` |
| `mfaChallenge`, `mfaChallengeExpires`, `mfaAttempts` | — | Reto del segundo paso del login (vigente 5 minutos) y contador de intentos. `select: false` |
| `underWatch`, `suspendedUntil`, `suspendedPermanently` | Boolean, Date, Boolean | Estado de moderación de la cuenta |
| `moderationHistory`, `roleHistory` | Array | Historial de decisiones y de cambios de rol. `select: false` |
| `deletionRequestedAt` | Date | Opcional, con índice. Solicitud de eliminación de la cuenta |

### Profile (1 a 1 con User)

| Campo | Tipo | Restricciones y descripción |
|---|---|---|
| `user` | ObjectId | FK → User. Req, Único |
| `name` | String | Req, máx. 100 |
| `birthDate` | String | Req, YYYY-MM-DD, edad ≥ 18 |
| `gender` | String | Req. Enum: mujer, hombre, no_binario, otra_identidad, prefiero_no_decir |
| `interestedIn` | String[] | Req, de 1 a 4 sin repetir. Enum: mujer, hombre, no_binario, otra_identidad |
| `lookingFor` | String | Req. Enum: relacion, amistad, conocer_personas, no_lo_se |
| `interests` | String[] | Def: []. Hasta 10 sin repetir, de 1 a 40 caracteres cada uno |
| `zodiacSign` | String | Opcional. Uno de los 12 signos |
| `bio` | String | Def: vacío, máx. 500 |
| `photos` | String[] | Req, de 1 a 6 nombres de archivo (se sirven desde `/uploads/profiles`) |
| `preferences` | Object | `minAge` (18–99, def. 18), `maxAge` (18–99, def. 99), `maxDistanceKm` (1–150, def. 50) |
| `location`, `locationUpdatedAt` | Point, Date | Opcional. Ubicación aproximada, índice 2dsphere |

### Consent

| Campo | Tipo | Restricciones y descripción |
|---|---|---|
| `user` | ObjectId | FK → User. Req, con índice |
| `type` | String | Req. Enum: privacy, terms, biometric, location |
| `version` | String | Req. Versión del texto aceptado |
| `acceptedAt` | Date | Def: ahora |
| `revokedAt` | Date | Def: nulo. Si es nulo, el consentimiento está vigente |

### VerificationSession y VerificationArchive

| Campo | Tipo | Restricciones y descripción |
|---|---|---|
| `user` | ObjectId | FK → User. Req |
| `provider` | String | Req. Hoy el valor es `support` (revisión manual) |
| `providerSessionId` | String | Req. Identificador de la solicitud; índice único con `provider` |
| `documentType` | String | Enum: ine, passport, driver_license |
| `evidence` | Object | `front`, `back` y `selfie` (binarios). `select: false` |
| `evidenceExpiresAt` | Date | Índice TTL: al vencer, la base elimina la evidencia |
| `retainAfterReview` | Boolean | Si Soporte puede consultar las fotos después de resolver |
| `supportReview` | Object | Decisión de Soporte: quién, cuándo, resultado y motivo |
| `status` | String | Enum: pending, approved, rejected, expired; Def: pending |
| `decidedAt` | Date | Fecha de la decisión |

`VerificationArchive` conserva copia de la evidencia (`_id`, `user`, `evidence`, `expiresAt`) durante el plazo original de siete días y se elimina sola mediante un índice TTL.

### Swipe

| Campo | Tipo | Restricciones y descripción |
|---|---|---|
| `from`, `to` | ObjectId | FK → User. Req. Quien evalúa y evaluado |
| `action` | String | Req. Enum: like, pass |
| `createdAt` | Date | Automático |

Índice único compuesto `(from, to)` e índice `(to, action)`.

### Match

| Campo | Tipo | Restricciones y descripción |
|---|---|---|
| `userA`, `userB` | ObjectId | FK → User. Req |
| `status` | String | Enum: active, ended; Def: active |
| `readBy` | ObjectId[] | Quién ya vio el aviso del match |
| `chatReadThrough` | Object | `userA` y `userB`: último mensaje leído por cada persona |
| `invitationRevision` | Number | Def: 0. Cambia cuando una invitación se actualiza (avisos en tiempo real) |
| `streak` | Object | `current` (Def: 0), `lastCountedDate` (YYYY-MM-DD), `unlockedAt` |

Índice único `(userA, userB)` e índices `(userA, status, _id)` y `(userB, status, _id)`.

### Message

| Campo | Tipo | Restricciones y descripción |
|---|---|---|
| `match` | ObjectId | FK → Match. Req |
| `sender`, `recipient` | ObjectId | FK → User. Req |
| `clientMessageId` | String | Req, máx. 64. Identificador del cliente; evita duplicados |
| `text` | String | Req, máx. 2000 |
| `reply` | Object | Opcional. `messageId`, `senderId` y `text` del mensaje citado |

Índice único `(match, sender, clientMessageId)` e índices `(match, _id)` y `(match, createdAt, _id)` para cargar el historial.

### Place

| Campo | Tipo | Restricciones y descripción |
|---|---|---|
| `name` | String | Máx. 100 |
| `address`, `hours` | String | Máx. 200 y 100 |
| `photos` | String[] | Fotos del lugar |
| `category` | String | Req. Enum: restaurante, cafe, parque |
| `location` | Object | Req. GeoJSON Point, índice 2dsphere |
| `source` | String | Req. Enum: google, community |
| `googlePlaceId` | String | Único (sparse); lugares de Google |
| `createdBy` | ObjectId | FK → User. Solo si `source` = community |
| `moderation` | Object | Decisión de Soporte |
| `status` | String | Enum: pending, approved, rejected, removed; Def: pending |
| `expiresAt` | Date | Índice TTL (caché de lugares de Google) |

### PlaceSearch

| Campo | Tipo | Restricciones y descripción |
|---|---|---|
| `key` | String | Consulta normalizada |
| `placeIds` | String[] | Resultados guardados |
| `expiresAt` | Date | Índice TTL: la caché dura 30 días |

### DateInvitation

| Campo | Tipo | Restricciones y descripción |
|---|---|---|
| `match` | ObjectId | FK → Match. Req; la racha debe estar cumplida |
| `sender`, `recipient` | ObjectId | FK → User. Req |
| `placeId` | String | Req si no hay `manualPlace`. Lugar del catálogo |
| `placeName`, `manualPlace` | String | Máx. 100 y 180. Nombre del lugar o dirección escrita |
| `coordinates` | Number[] | Req. [longitud, latitud] |
| `startsAt` | Date | Req. Fecha y hora de la cita |
| `note` | String | Máx. 300 |
| `status` | String | Enum: pending, accepted, declined; Def: pending |
| `proposedBy`, `revision` | ObjectId, Number | Quién propuso otra hora y número de revisión |
| `manualConfirmedBy` | ObjectId[] | Quién confirmó manualmente |
| `confirmedAt`, `confirmationMethod` | Date, String | Enum: location, manual |
| `reviewDeadline`, `reviewsPublishedAt` | Date | Cierre de la ventana de reseñas (7 días) y publicación |

### DateCheckin

| Campo | Tipo | Restricciones y descripción |
|---|---|---|
| `invitation` | ObjectId | FK → DateInvitation. Req |
| `user` | ObjectId | FK → User. Req |
| `participants` | ObjectId[] | Las dos personas de la cita |
| `at` | Date | Req. Momento de la comprobación |
| `distanceMeters`, `accuracyMeters` | Number | Req, ≥ 0 |
| `withinRadius` | Boolean | Req. Si estuvo dentro de los 150 m |

Índice único `(invitation, user)`. **No se guardan las coordenadas del check-in**, solo la distancia y el resultado.

### Review

| Campo | Tipo | Restricciones y descripción |
|---|---|---|
| `dateEvent` | ObjectId | FK → DateInvitation. Req; la cita debe estar confirmada |
| `match` | ObjectId | FK → Match. Req |
| `author`, `subject` | ObjectId | FK → User. Req. Quien reseña y quien recibe la reseña |
| `rating` | Number | Req, entero de 1 a 5 |
| `comment` | String | Máx. 300 |
| `status` | String | Enum: hidden, published; Def: hidden |
| `publishedAt` | Date | Cuando ambas personas calificaron |

Índice único `(dateEvent, author)` e índice `(subject, status, publishedAt)` para el perfil público.

### Report

| Campo | Tipo | Restricciones y descripción |
|---|---|---|
| `type` | String | Req. Enum: message, profile, photo, review |
| `target` | ObjectId | Req. Elemento reportado |
| `reporter`, `reportedUser` | ObjectId | Req |
| `photo` | String | Opcional. Foto reportada |
| `reason` | String | Req, máx. 300 |
| `priority` | Number | Enum: 1, 2, 3; Def: 2 |
| `status` | String | Enum: pending, in_review, resolved; Def: pending |
| `audit` | Array | Historial de cambios de estado con autor y nota |
| `sanction` | Object | `action` (warn, watch, suspend, ban, restore), `note`, `days` (1–30) y autor |

Índice único `(reporter, type, target, photo)` e índice `(status, priority, _id)` para la cola.

### Block

| Campo | Tipo | Restricciones y descripción |
|---|---|---|
| `from`, `to` | ObjectId | Req. Quien bloquea y bloqueada |

### SupportInvitation y StreakJob

| Colección | Campos |
|---|---|
| `SupportInvitation` | `email` (Único), `tokenHash` (Único), `invitedBy` (FK → User), `expiresAt` (índice TTL). Enlace de un solo uso |
| `StreakJob` | Clave de la tarea y `lastProcessedDate` (YYYY-MM-DD). Hace idempotente la tarea diaria de la racha |

### Relaciones

| Origen | Cardinalidad | Destino | Campo |
|---|---|---|---|
| User | 1 a 1 | Profile | `Profile.user` |
| User | 1 a N | Consent, VerificationSession, Swipe, Message, Place, DateCheckin, Report, Block | `Consent.user`, `VerificationSession.user`, `Swipe.from`/`to`, `Message.sender`, `Place.createdBy`, `DateCheckin.user`, `Report.reporter`, `Block.from`/`to` |
| User | N a N | User | `Match.userA` y `Match.userB` |
| Match | 1 a N | Message, DateInvitation | `Message.match`, `DateInvitation.match` |
| DateInvitation | 1 a N | DateCheckin, Review | `DateCheckin.invitation`, `Review.dateEvent` |
| User | 1 a N | Review | `Review.author`, `Review.subject` |

### Índices principales

| Colección | Índice | Tipo | Propósito |
|---|---|---|---|
| User | `email` | Único | Evitar correos duplicados |
| Profile | `user` | Único | Un perfil por usuario |
| Profile, Place | `location` | 2dsphere | Búsqueda por cercanía |
| Swipe | `(from, to)` | Único compuesto | No repetir perfiles evaluados |
| Match | `(userA, userB)` | Único compuesto | Evitar matches duplicados |
| Message | `(match, sender, clientMessageId)` | Único compuesto | Evitar mensajes duplicados |
| Message | `(match, _id)` | Compuesto | Cargar el historial en orden |
| Place | `googlePlaceId` | Único (sparse) | Evitar duplicar lugares de Google |
| DateCheckin | `(invitation, user)` | Único compuesto | Una comprobación por persona y cita |
| Review | `(dateEvent, author)` | Único compuesto | Una reseña por persona y cita |
| Report | `(reporter, type, target, photo)` | Único compuesto | Un reporte por persona y elemento |
| VerificationSession, PlaceSearch, Place, SupportInvitation, VerificationArchive | `expiresAt` o `evidenceExpiresAt` | TTL | Eliminación automática al vencer |

---

## 10. Endpoints

Contrato real de la API, tomado de `src/modules/*/*.routes.js`. Todas las rutas cuelgan de `/api`. **Acceso:** *Pública*; *Sesión* (JWT); ✔ *Sesión con identidad aprobada*; *Soporte* (moderador o administrador); *Admin* (solo administrador). La referencia completa, con códigos de respuesta y ejemplos, está en el archivo `Referencia-de-la-API.md`.

| Método | Ruta | Descripción | Acceso | Historia |
|---|---|---|---|---|
| POST | `/auth/register` | Registro con correo, contraseña y consentimientos | Pública | US-01, US-33 |
| GET | `/auth/verify-email` | Confirmación de correo (enlace de un solo uso, 24 h) | Pública | US-01 |
| POST | `/auth/login` | Inicio de sesión; con MFA responde 202 con un reto | Pública | US-02 |
| POST | `/auth/login/totp` | Segundo paso con código de Google Authenticator o de recuperación | Pública | US-02 |
| POST | `/auth/forgot-password` · `/auth/reset-password` | Recuperación de contraseña por correo (enlace de 1 h) | Pública | US-03 |
| GET · POST | `/auth/mfa` · `/auth/mfa/setup` · `/auth/mfa/enable` · `/auth/mfa/disable` | Estado, configuración, activación y desactivación del autenticador | Sesión | US-02 |
| GET | `/auth/verification-status` | Estado de la verificación | Sesión | US-04 |
| GET · POST · DELETE | `/consents/me` · `/consents/:type` | Consultar, registrar y revocar consentimientos | Sesión | US-33, US-34 |
| POST | `/verification/sessions` | Solicitar la verificación con fotos del documento y selfie | Sesión | US-04, US-05 |
| GET | `/verification/sessions/current` | Estado de mi solicitud | Sesión | US-04 |
| POST · GET · PATCH | `/profiles/me` | Crear, consultar y editar mi perfil | ✔ | US-07, US-08 |
| PUT | `/profiles/me/photos` | Reemplazar las fotos (1 a 6) | ✔ | US-07 |
| PUT · DELETE | `/profiles/me/location` | Guardar o borrar mi ubicación | ✔ | US-34 |
| PATCH | `/profiles/me/preferences` | Edad y distancia del descubrimiento | ✔ | US-10 |
| GET | `/profiles/:id` | Perfil público con promedio y reseñas publicadas | ✔ | US-09 |
| GET | `/discovery` | Perfiles para evaluar | ✔ | US-10 |
| POST | `/swipes` | «Me gusta» o «pasar»; con reciprocidad crea el match | ✔ | US-11, US-12 |
| GET · DELETE | `/matches` · `/matches/:id` | Listar y deshacer matches | Sesión | US-12, US-15 |
| GET | `/conversations` · `/matches/:id/messages` | Lista de conversaciones e historial | ✔ | US-13, US-14 |
| WS | `message:send` · `message:new` | Mensajes en tiempo real (salas `user:<id>`) | Sesión | US-13 |
| GET | `/config/streak` | Umbral de la racha (3 a 5 días) | ✔ | US-16, US-17 |
| GET · POST | `/places` · `/places/address-search` · `/places/:placeId` | Lugares de Google Places y búsqueda de direcciones | ✔ | US-19 |
| GET | `/places/community` · `/places/community/catalog` · `/places/community/:id` | Catálogo comunitario | ✔ | US-19, US-20 |
| POST | `/places/proposals` | Proponer un lugar | ✔ | US-20 |
| POST · GET | `/matches/:matchId/invitations` | Invitar a cita y listar invitaciones | ✔ | US-22 |
| PATCH | `/matches/:matchId/invitations/:invitationId` | Aceptar, rechazar o proponer otra hora | ✔ | US-23 |
| POST | `…/invitations/:invitationId/check-ins` | Verificación por geolocalización (150 m, 30 min) | ✔ | US-24 |
| POST · GET | `…/manual-confirmations` · `…/confirmation` | Confirmación manual y su estado | ✔ | US-25 |
| GET · POST | `…/invitations/:invitationId/review` | Estado de las reseñas y envío de la mía | ✔ | US-26, US-27, US-29 |
| GET · PATCH | `/notifications` · `/notifications/:id/read` | Avisos | Sesión | US-12 |
| POST | `/reports` | Reportar mensajes, perfiles, fotos o reseñas | ✔ | US-28 |
| GET · PATCH · POST | `/moderation/reports` · `…/:id` · `…/:id/sanction` | Cola de reportes y sanciones | Soporte | US-30, US-31 |
| GET · POST · PATCH | `/moderation/places` · `…/address-search` · `…/:id` · `…/:id/photos` | Lugares comunitarios y su publicación con fotos | Soporte | US-21, US-32 |
| GET · PATCH | `/moderation/verifications` · `…/:id/evidence/:slot` · `…/:id/review` | Revisión manual de identidad | Soporte | US-04, US-06 |
| GET · PATCH | `/moderation/users` · `…/:id/status` | Cuentas y su estado | Soporte | US-31 |
| PATCH | `/moderation/users/:id/role` | Cambiar el rol de una cuenta | Admin | — |
| POST · GET | `/moderation/support-invitations` · `/moderation/activity` | Altas de Soporte por invitación y actividad | Soporte | — |
| POST | `/auth/support-invitations/accept` | Activar una cuenta de Soporte con el enlace | Pública | — |
| GET · PUT · DELETE | `/users/me/blocks` · `/users/me/blocks/:id` | Listar, crear y quitar bloqueos | Sesión | US-28 |
| POST | `/users/me/deletion-requests` | Solicitud de eliminación de la cuenta (ARCO) | Sesión | US-35 |
| GET | `/health` | Estado del servicio | Pública | — |

---

## 11. Guía del backend

### 11.1 Requisitos

Node.js 22.18 o superior (22) o 24.12 o superior (la integración continua usa Node 24), npm y una cuenta gratuita de MongoDB Atlas (o un *replica set* local, necesario para las transacciones).

### 11.2 Instalación y ejecución

```bash
git clone https://github.com/Rate-M/ratem-backend.git
cd ratem-backend
npm ci
cp .env.example .env     # completar MONGODB_URI y JWT_SECRET
npm run dev              # http://localhost:3000/api/health
```

| Script | Descripción |
|---|---|
| `npm run dev` | Servidor en modo desarrollo con recarga automática (nodemon) |
| `npm start` | Servidor en modo producción |
| `npm run lint` | Análisis con ESLint |
| `npm test` | Pruebas con Jest y Supertest, con reporte de cobertura en `coverage/` |
| `npm run deletions:process` | Procesa las solicitudes de eliminación de cuenta pendientes |

### 11.3 Estructura del proyecto

```text
src/
├── app.js               aplicación Express (middleware global y rutas)
├── server.js            arranque: base de datos, Socket.io y tarea de la racha
├── config/              conexión a MongoDB, correo y variables de entorno
├── middlewares/         autenticación JWT, roles, identidad aprobada, origen de confianza y operadores NoSQL
├── realtime/            Socket.io (salas por persona)
└── modules/
    ├── auth/            registro, login, recuperación, confirmación de correo y MFA (TOTP)
    ├── users/           bloqueos, estado de la cuenta y eliminación
    ├── consents/        consentimientos versionados
    ├── verification/    solicitudes de identidad, evidencia y archivo
    ├── profiles/        perfil, fotos, ubicación y preferencias
    ├── discovery/       descubrimiento de perfiles
    ├── swipes/          «me gusta» y «pasar»
    ├── matches/         matches y avisos
    ├── messages/        conversaciones e historial
    ├── streaks/         racha y tarea programada
    ├── places/          Google Places con caché y catálogo comunitario
    ├── dates/           invitaciones, verificación por GPS y confirmación manual
    ├── reviews/         reseñas mutuas y filtro de lenguaje
    ├── moderation/      reportes, sanciones, panel de Soporte y revisión de identidad
    └── config/          parámetros públicos (umbral de la racha)
tests/                   pruebas unitarias y de integración (Jest + Supertest)
scripts/                 despliegue, servidor de pruebas E2E y mantenimiento
docs/                    notas técnicas por funcionalidad
```

> La estructura que aparecía en versiones anteriores de este documento (`services/`, `jobs/`) era una propuesta; en el código cada módulo contiene su propio servicio y la tarea programada vive en `modules/streaks/`.

---

## 12. Verificación de identidad manual

La identidad **ya no se valida con un servicio externo**: la revisión la hace el equipo de Soporte desde su panel.

1. La persona acepta la autorización (consentimiento biométrico), elige su documento (INE, pasaporte o licencia) y envía **foto del frente, del reverso (si aplica) y una selfie**.
2. Un moderador o administrador abre **Soporte → Verificaciones**, revisa las fotos, comprueba la identidad, la vigencia del documento y la **mayoría de edad**, y registra la aprobación o el rechazo con su motivo.
3. La persona consulta el resultado en **Verifica tu identidad**. Con la identidad aprobada se habilitan el descubrimiento, el chat, las citas y las reseñas.

**Tratamiento de las fotos** (privacidad, RNF-03): se guardan en MongoDB de forma temporal. Solo la cuenta de Soporte con autorización vigente puede verlas. En las solicitudes enviadas con el aviso de privacidad actual, las fotos de una solicitud resuelta pueden consultarse hasta siete días después del envío; en las solicitudes anteriores se eliminan al resolverse. Revocar el consentimiento biométrico elimina las fotos pendientes. La eliminación es automática mediante índices TTL.

**Altas del equipo de Soporte:** una cuenta con permiso de invitar crea una invitación de un solo uso (`/moderation/support-invitations`); la persona invitada la activa en `/activar-soporte`.

> El código conserva un adaptador del proveedor de verificación (`modules/verification/providers/didit.provider.js`) que **no se usa en el flujo actual** y no tiene ruta de entrada para su notificación. Se recomienda retirarlo o documentarlo como código heredado. Las variables `KYC_*` ya no son necesarias.

---

## 13. Seguridad

El análisis completo está en `Seguridad.md`. Resumen de los controles del backend:

| Área | Control |
|---|---|
| Contraseñas | bcrypt; recuperación por enlace de un solo uso (1 h); la respuesta no revela si el correo existe |
| Sesión | JWT en la cabecera `Authorization`; la cuenta se **revalida en cada solicitud** (suspensiones y baneos surten efecto de inmediato) |
| MFA | TOTP (Google Authenticator) opcional, con secreto cifrado, rechazo de códigos reutilizados y códigos de recuperación de un solo uso |
| Límite de intentos | 5 por minuto en login, MFA y ajustes de seguridad (`express-rate-limit`; el sexto responde 429) |
| Autorización | `requireVerification` (identidad aprobada) y roles `user`, `moderator`, `admin`; el cambio de rol es solo del administrador |
| Cabeceras y orígenes | `helmet`, CORS limitado y rechazo de orígenes ajenos en solicitudes que cambian estado |
| Inyección | `express-validator` en las rutas y rechazo de claves con operadores de MongoDB (`$ne`, `$gt`) |
| Archivos | `multer` con tipos JPG o PNG, máximo 5 MB y 6 fotos |
| Privacidad | Consentimientos versionados y revocables; eliminación de cuenta con borrado en cascada; la ubicación del check-in no se guarda |
| Registro | JSON sin cuerpos, tokens ni correos |

**Limitaciones conocidas:** no hay lista de sesiones activas ni cierre remoto por dispositivo; la recuperación de contraseña es solo por correo (alcance de US-03); no hay alertas ni métricas agregadas.

---

## 14. Pruebas

El plan, los casos de prueba y el registro de defectos están en `Testing/` (`Plan_pruebas.md`, `Casos_prueba.md`, `Registro_defectos.md`).

| Tipo | Herramienta | Alcance |
|---|---|---|
| Unitarias y de integración | Jest + Supertest + `mongodb-memory-server` | 33 archivos en `tests/`: autenticación y MFA, consentimientos, verificación, perfiles, descubrimiento, matches, mensajes, racha, lugares, invitaciones, asistencia, reseñas, moderación y eliminación de cuenta |
| Seguridad | Jest | `request-security`, `moderation`, `report-sanctions`, `manual-verification` y `support-invitations` |
| Cobertura | Jest | Reporte en `coverage/`, publicado como artefacto `cobertura-jest` en cada ejecución de la integración continua |

**Resultado del 4 de diciembre de 2026 (`c2c80dc`):** 240 de 303 pruebas aprobadas en un entorno sin acceso al binario de MongoDB; las 63 restantes (13 archivos) requieren descargarlo y se confirman con la integración continua. Los escenarios E2E del frontend (Playwright) cubren la aprobación de identidad por Soporte, la asistencia con reseñas, la búsqueda de lugares y la publicación de un lugar con fotos.

---

## 15. Operación y despliegue

El detalle está en `Operacion-y-despliegue.md`.

| Tema | Descripción |
|---|---|
| Producción | <https://rateandrated.com>, en DigitalOcean con DNS y certificados de Cloudflare |
| Base de datos | MongoDB Atlas |
| Proceso | Servicio `systemd` (`rateandrated.service`) |
| Integración continua | GitHub Actions (`.github/workflows/ci.yml`): `npm ci`, `npm test -- --runInBand` y subida de la cobertura |
| Despliegue continuo | En cada `push` a `main` el flujo se conecta por SSH y ejecuta `scripts/deploy/deploy-production.sh`: instala dependencias si cambiaron, reinicia el servicio y comprueba `/api/health`; si falla, **vuelve a la versión anterior** |
| Registro | `morgan` en JSON (método, ruta, estado y duración) y errores 5xx; se consultan con `journalctl -u rateandrated.service` |
| Estado | `GET /api/health` |

---

## 16. Estado del MVP (4 de diciembre de 2026)

| Flujo del MVP | Estado |
|---|---|
| Registro, consentimientos, confirmación de correo, login y recuperación | Completo, con MFA opcional |
| Verificación de identidad | Completo, **manual por Soporte** |
| Perfil, fotos y ubicación | Completo |
| Descubrimiento (con filtros) y match | Completo |
| Chat en tiempo real y racha | Completo |
| Lugares (Google Places y catálogo comunitario) e invitación a cita | Completo, con proponer otra hora |
| Asistencia por GPS o manual | Completo |
| Reseñas mutuas y filtro de lenguaje | Completo |
| Moderación, reportes y panel de Soporte | Adelantado del Sprint 6 |
| Pendiente | Validar los flujos completos en producción, E2E de autenticación y recuperación de contraseña, y gestión de sesiones por dispositivo |

---
## Referencias

- The Competitive Intelligence Unit (2026). Uso de aplicaciones de citas en México.
- Norton (2025). Ciberdelincuencia en aplicaciones de citas en México.
- Sumsub, citado en El CEO (2026). Fraudes en aplicaciones de citas en México.
- GBG (s. f.). Estudio sobre verificación de identidad en aplicaciones de citas (Reino Unido).