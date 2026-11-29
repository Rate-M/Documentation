# Rate&Rated · Análisis de riesgos por sprint

> **Cambio de nombre:** el proyecto, antes **RateM**, ahora es **Rate&Rated**. Los repositorios conservan el nombre original.

**Metodología:** Scrum · **Escala:** probabilidad (P) e impacto (I) de 1 a 5; nivel = P × I (16 o más Extremo, 10 a 15 Alto, menos de 10 Medio o Bajo, según la matriz del proyecto). La matriz completa de 19 riesgos está en el archivo *Pronóstico de riesgos.xlsx*; aquí se presenta la revisión de cada sprint con los riesgos relevantes, el estado observado y la acción.

> **Cómo se actualiza:** al final de cada Sprint Review el equipo revisa la tabla del siguiente sprint, ajusta P e I según lo ocurrido y registra los riesgos nuevos. Las columnas *Estado observado* de los sprints 1 a 4 se infieren del código y de los entregables del repositorio; el equipo debe confirmarlas.

## Sprint 1 · Cimientos (28/09 – 09/10/2026) · autenticación, perfil y base legal

| ID | Riesgo | P | I | Nivel | Mitigación | Estado observado |
|---|---|---|---|---|---|---|
| R-01 | Abandono de un integrante | 2 | 5 | 10 | Revisión cruzada y programación en pares |
| R-02 | Curva de aprendizaje (Express, MongoDB, Socket.io) | 4 | 5 | 20 | Semana de capacitación y plantilla base | Mitigado: la estructura por módulos está estable |
| R-08 | Fallos de seguridad y filtración de información | 2 | 5 | 10 | bcrypt, JWT, validación, rate limiting, secretos fuera del repositorio | Mitigado: pruebas de autenticación y consentimientos |
| R-16 | Incumplimiento de la LFPDPPP | 3 | 5 | 15 | Aviso de privacidad y términos versionados; consentimientos separados | Mitigado: avisos v1 en `docs/` y revocación implementada |

## Sprint 2 · Verificación de identidad (12/10 – 23/10/2026)

| ID | Riesgo | P | I | Nivel | Mitigación | Estado observado |
|---|---|---|---|---|---|---|
| R-12 | Proveedor de verificación inaccesible por costo | 4 | 5 | 20 | Sandbox, servicio intercambiable, plan B manual | Mitigado: proveedor intercambiable (`KYC_PROVIDER`) |
| R-07 | Fallos al implementar APIs externas | 3 | 4 | 12 | Servicio aislado con interfaz común y mocks | Mitigado: webhook firmado y proveedor simulado en pruebas |

## Sprint 3 · Match y mensajería (26/10 – 06/11/2026)

| ID | Riesgo | P | I | Nivel | Mitigación | Estado observado |
|---|---|---|---|---|---|---|
| R-02 | Curva de aprendizaje de Socket.io | 3 | 4 | 12 | Pruebas de concurrencia y reconexión | Mitigado: pruebas de concurrencia y reconexión en `chat-socket.test.js` y `chat-concurrency-reconnection.test.js` |
| R-05 | Retraso por otras responsabilidades | 4 | 3 | 12 | Velocidad conservadora | Vigente |

## Sprint 4 · Racha, lugares e invitación (09/11 – 20/11/2026)

| ID | Riesgo | P | I | Nivel | Mitigación | Estado observado |
|---|---|---|---|---|---|---|
| R-18 | Subestimación del esfuerzo de las historias | 4 | 4 | 16 | Medir la velocidad real y proteger el MVP | Vigente: parte de la lógica de citas sigue en modo demo |
| R-07 | Costos y límites de Google Places | 3 | 4 | 12 | Caché de 30 días y radio limitado | Mitigado: `places-cache.test.js` |
| R-20 | Errores de racha por zonas horarias y cambios de horario | 3 | 4 | 12 | Cómputo por día local y pruebas de zonas | Mitigado: pruebas en backend y RM-80 en frontend |

## Sprint 5 · Confirmación de cita y reseñas (23/11 – 04/12/2026)

| ID | Riesgo | P | I | Nivel | Mitigación | Estado observado |
|---|---|---|---|---|---|---|
| R-14 | Falla o imposibilidad de probar la geolocalización | 4 | 4 | 16 | Radio y ventana configurables, escenarios simulados, confirmación manual | Mitigado en frontend (RM-100); backend pendiente |
| R-17 | Sin usuarios reales para validar reseñas y rachas | 5 | 3 | 15 | Datos de ejemplo y piloto en el Sprint 6 | Vigente |
| R-21 | Reseñas y asistencia sin implementación en el backend | 4 | 4 | 16 | Priorizar las rutas de reseñas y asistencia (defecto D-06) | Abierto |
| R-22 | Correos no enviados a usuarios reales | 3 | 4 | 12 | Configurar SMTP real (defecto D-04) | Abierto |
| R-23 | Filtro de lenguaje inconsistente entre frontend y backend | 3 | 2 | 6 | Alinear el frontend con el backend (D-01, D-02) | Abierto |

## Sprint 6 · Comunidad y moderación (07/12 – 18/12/2026)

| ID | Riesgo | P | I | Nivel | Mitigación |
|---|---|---|---|---|---|
| R-17 | Sin usuarios para el piloto | 5 | 3 | 15 | Convocar usuarios de prueba desde el Sprint 5 |
| R-24 | Despliegue con retraso o errores de configuración | 3 | 4 | 12 | Preparar `.env.example`, checklist de despliegue y README |
| R-25 | Falta de MFA y de gestión de sesiones | 3 | 3 | 9 | Documentar como alcance futuro; priorizar según el Product Owner |

> Los riesgos R-20 a R-25 son nuevos respecto a la matriz inicial de 19 riesgos (R-01 a R-19); deben agregarse al archivo *Pronóstico de riesgos.xlsx* para mantenerlos sincronizados.