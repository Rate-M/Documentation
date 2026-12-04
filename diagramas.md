# Rate&Rated · Diagramas

## Diagramas del sistema

El diseño del sistema se documenta con **29 diagramas UML** elaborados a partir de los requisitos funcionales (RF-01 a RF-11) y las historias de usuario (US-01 a US-35). Representan el diseño propuesto en las Unidades 1 y 2; sus mensajes y componentes son conceptuales. Las imágenes están en [`diagramas/`](./diagramas).

| Tipo | Cantidad |
|---|---|
| Casos de uso | 11 |
| Actividades | 5 |
| Clases | 3 |
| Componentes | 1 |
| Despliegue | 1 |
| Estados | 3 |
| Secuencia | 5 |
| **Total** | **29** |

### Casos de uso

#### Acceso y autenticación (RF-01)

![Casos de uso: Acceso y autenticación (RF-01)](./diagramas/01-cu-acceso-autenticacion.png)

#### Verificación de identidad (RF-02)

![Casos de uso: Verificación de identidad (RF-02)](./diagramas/02-cu-verificacion-identidad.png)

#### Gestión de perfiles (RF-03)

![Casos de uso: Gestión de perfiles (RF-03)](./diagramas/03-cu-gestion-perfiles.png)

#### Descubrimiento y match (RF-04)

![Casos de uso: Descubrimiento y match (RF-04)](./diagramas/04-cu-descubrimiento-match.png)

#### Mensajería (RF-05)

![Casos de uso: Mensajería (RF-05)](./diagramas/05-cu-mensajeria.png)

#### Rachas de conversación (RF-06)

![Casos de uso: Rachas de conversación (RF-06)](./diagramas/06-cu-rachas.png)

#### Mapa y lugares (RF-07)

![Casos de uso: Mapa y lugares (RF-07)](./diagramas/07-cu-mapa-lugares.png)

#### Invitaciones y citas (RF-08)

![Casos de uso: Invitaciones y citas (RF-08)](./diagramas/08-cu-invitaciones-citas.png)

#### Reseñas mutuas (RF-09)

![Casos de uso: Reseñas mutuas (RF-09)](./diagramas/09-cu-resenas-mutuas.png)

#### Moderación de contenido (RF-10)

![Casos de uso: Moderación de contenido (RF-10)](./diagramas/10-cu-moderacion.png)

#### Privacidad y derechos (RF-11)

![Casos de uso: Privacidad y derechos (RF-11)](./diagramas/11-cu-privacidad-derechos.png)

### Actividades

#### Registro y verificación

![Actividades: Registro y verificación](./diagramas/12-act-registro-verificacion.png)

#### Match, chat y racha

![Actividades: Match, chat y racha](./diagramas/13-act-match-chat-racha.png)

#### Invitación y confirmación

![Actividades: Invitación y confirmación](./diagramas/14-act-invitacion-confirmacion.png)

#### Reseñas y publicación conjunta

![Actividades: Reseñas y publicación conjunta](./diagramas/15-act-resenas-publicacion.png)

#### Moderación y reportes

![Actividades: Moderación y reportes](./diagramas/16-act-moderacion-reportes.png)

### Clases

#### Relaciones entre las 12 colecciones

![Clases: Relaciones entre las 12 colecciones](./diagramas/17-cl-relaciones-colecciones.png)

#### Usuarios, interacciones y mensajería (1/2)

![Clases: Usuarios, interacciones y mensajería (1/2)](./diagramas/18-cl-usuarios-interacciones-mensajeria.png)

#### Citas, reseñas y seguridad (2/2)

![Clases: Citas, reseñas y seguridad (2/2)](./diagramas/19-cl-citas-resenas-seguridad.png)

### Componentes

#### Arquitectura lógica

![Componentes: Arquitectura lógica](./diagramas/20-componentes-arquitectura.png)

### Despliegue

#### Despliegue

![Despliegue: Despliegue](./diagramas/21-despliegue.png)

> **Actualizar:** el diagrama original contempla Render y Vercel. El proyecto se desplegará en **DigitalOcean** con **Cloudflare** (DNS, proxy y certificados) y la base de datos en **MongoDB Atlas**; el diagrama debe redibujarse con esa arquitectura antes de la entrega final.

### Estados

#### Verificación de identidad

![Estados: Verificación de identidad](./diagramas/22-est-verificacion.png)

#### Invitación y cita

![Estados: Invitación y cita](./diagramas/23-est-invitacion-cita.png)

#### Ciclo de vida de la reseña

![Estados: Ciclo de vida de la reseña](./diagramas/24-est-resena.png)

### Secuencia

#### Registro y verificación

![Secuencia: Registro y verificación](./diagramas/25-sec-registro-verificacion.png)

#### Descubrimiento, match y chat

![Secuencia: Descubrimiento, match y chat](./diagramas/26-sec-descubrimiento-match-chat.png)

#### Racha diaria sin doble cómputo

![Secuencia: Racha diaria sin doble cómputo](./diagramas/27-sec-racha-diaria.png)

#### Invitación y confirmación de cita

![Secuencia: Invitación y confirmación de cita](./diagramas/28-sec-invitacion-confirmacion.png)

#### Reseñas mutuas y correcciones

![Secuencia: Reseñas mutuas y correcciones](./diagramas/29-sec-resenas-mutuas.png)