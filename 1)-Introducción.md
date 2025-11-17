1). Introducción  
Plataforma Web de Reserva y Control de Salas de Estudio (SRSE)

---

### 1.1 Objetivo del Documento

El presente documento contiene la **Especificación de Requerimientos de Software (SRS)** de la **Plataforma Web de Reserva y Control de Salas de Estudio (SRSE)**.

Su propósito es definir, de manera clara y estructurada, todos los **requerimientos funcionales**, **no funcionales** y de **interfaz** necesarios para el desarrollo del sistema, con el fin de garantizar que el producto final cumpla con las necesidades de la biblioteca universitaria y de sus usuarios (estudiantes, administradores y bibliotecarios).

La SRSE busca **automatizar y centralizar** los procesos de:

- Consulta de disponibilidad de salas de estudio.  
- Reserva, modificación y cancelación de reservas.  
- Control de asistencia mediante check-in y gestión de no-show.  
- Aplicación de sanciones y bloqueo de usuarios.  
- Generación de reportes de uso y auditoría de acciones.

Este documento actúa como **guía técnica y de comunicación** entre los distintos participantes del proyecto, asegurando una comprensión común sobre el funcionamiento, el alcance y los objetivos del sistema durante todo su ciclo de vida.

---

### 1.2 Estructura y Convenciones Utilizadas

El documento sigue la organización recomendada por la norma **IEEE Std 830-1998 (Recommended Practice for Software Requirements Specifications)**, adaptada al contexto del proyecto SRSE para mantener orden, legibilidad y coherencia técnica.

Para facilitar la lectura y el seguimiento del desarrollo, los requerimientos se pueden clasificar según su nivel de prioridad:

- **Alta prioridad**: imprescindible para el funcionamiento central del sistema (por ejemplo, reserva de salas, autenticación, consulta de disponibilidad).  
- **Media prioridad**: mejora la experiencia de usuario o la eficiencia, sin ser crítica para la operación básica (por ejemplo, reportes avanzados, filtros adicionales).  
- **Baja prioridad**: funcionalidades deseables que pueden ser consideradas para versiones futuras (por ejemplo, integraciones externas, personalización avanzada).

**Convenciones y estilo utilizados en el documento:**

- **Negrita**: para resaltar conceptos importantes, entidades o roles (por ejemplo, **Sala**, **Reserva**, **Usuario**, **Administrador**, **Estudiante**).  
- *Cursiva*: para indicar acciones del usuario o respuestas del sistema (por ejemplo, *realizar reserva*, *enviar recordatorio*, *marcar no-show*).  
- `Monoespaciado`: para nombres de campos, identificadores o variables (por ejemplo, `ID_SALA`, `ID_RESERVA`, `ROL_ESTUDIANTE`).  

Se utiliza **numeración jerárquica** (1, 1.1, 1.2, 2.1, 3.1, etc.) y **referencias cruzadas** entre secciones (por ejemplo, *[ver Sección 3.1 Requerimientos Funcionales]* o *[ver Sección 4.2 Modelo de Dominio]*) para mantener la trazabilidad entre los requerimientos y los modelos de análisis/diseño.

---

### 1.3 Público al que se Dirige este Documento

Este documento está dirigido a todas las personas involucradas en el análisis, diseño, construcción, despliegue, uso y mantenimiento de la **Plataforma Web de Reserva y Control de Salas de Estudio (SRSE)**.

Principales grupos de lectores:

- **Desarrolladores y diseñadores de software**: encargados de implementar las funcionalidades del sistema según los requerimientos especificados.  
- **Coordinadores y gerentes del proyecto**: responsables de planificar, supervisar y validar el avance del desarrollo.  
- **Administradores de la biblioteca / personal institucional**: gestionan salas, usuarios, políticas de uso y reportes globales.  
- **Bibliotecarios u operadores del sistema**: gestionan la operación diaria de las reservas y apoyan a los estudiantes.  
- **Estudiantes / usuarios finales**: hacen uso del sistema para consultar disponibilidad y reservar salas (no suelen leer el SRS completo, pero pueden conocer su propósito).  
- **Equipo de pruebas y control de calidad (QA)**: verifica que cada requerimiento se implemente y funcione correctamente.  
- **Redactores técnicos / documentadores**: mantienen consistencia en la terminología y documentación asociada.

**Guía rápida de lectura según el perfil del lector:**

| **Rol o Perfil**                     | **Secciones Recomendadas** | **Finalidad** |
|--------------------------------------|----------------------------|---------------|
| Público general o interesados        | Secciones 1 y 2            | Comprender el contexto, alcance y objetivos generales del sistema. |
| Desarrolladores y testers            | Secciones 3 y 4            | Consultar los requerimientos funcionales/no funcionales y el modelo de dominio. |
| Gerentes o coordinadores del proyecto | Secciones 1, 2 y 3        | Revisar el alcance, restricciones, prioridades y dependencias. |
| Administradores y personal de biblioteca | Secciones 2.3 y 3       | Entender flujos de trabajo, roles, permisos y funcionalidades clave. |
| Equipo de pruebas y control de calidad | Secciones 3 y 5          | Verificar criterios de aceptación, escenarios de calidad y casos de prueba derivados. |
| Redactores técnicos                  | Secciones 1 y 5            | Mantener coherencia conceptual y terminológica en la documentación. |

Esta estructura modular permite una lectura selectiva, facilitando que cada perfil se enfoque en las secciones más relevantes para su rol dentro del proyecto.

---

### 1.4 Alcance y Funcionalidad del Sistema

La **Plataforma Web de Reserva y Control de Salas de Estudio (SRSE)** es una herramienta digital orientada a **modernizar y automatizar** la gestión de reservas de salas en una biblioteca universitaria.

El sistema se basa en una **arquitectura web**, accesible desde navegadores modernos, que permite a los usuarios interactuar desde distintos dispositivos con conexión a Internet (computadores de escritorio, portátiles, tablets, smartphones).

**Principales capacidades del sistema:**

- **Administradores / Personal de biblioteca**  
  - Configurar y administrar salas (crear, editar, desactivar).  
  - Definir políticas de uso (duración máxima, límites de reservas, ventanas de cancelación, reglas de sanción).  
  - Consultar reportes globales de uso y ocupación.  
  - Gestionar usuarios y roles.  
  - Revisar el registro de auditoría (acciones críticas realizadas en el sistema).

- **Estudiantes**  
  - Autenticarse con sus credenciales institucionales.  
  - Consultar disponibilidad de salas por fecha, hora y sala.  
  - Crear, modificar y cancelar reservas dentro de las políticas establecidas.  
  - Realizar *check-in* para confirmar su asistencia.  
  - Visualizar su historial de reservas y estados (confirmada, cancelada, no-show).

- **Beneficios esperados:**

  - **Automatización:** disminuye la dependencia de procesos manuales (reservas por papel, llamadas o correos).  
  - **Centralización:** consolida toda la información de salas, reservas, usuarios y sanciones en un único sistema.  
  - **Optimización del uso de espacios:** reduce conflictos de horarios y mejora la planificación del uso de las salas.  
  - **Seguridad y trazabilidad:** mantiene registro de acciones, accesos y cambios relevantes.  
  - **Accesibilidad:** interfaz web responsiva, utilizable desde distintos dispositivos y navegadores.

**Fuera del alcance actual (versión 1.0):**

- Integración con sistemas externos de calendario (por ejemplo, Google Calendar u Office 365).  
- Aplicaciones móviles nativas (Android / iOS).  
- Módulos avanzados de analítica predictiva o recomendación de horarios.  
- Integración con sistemas de control físico de acceso (cerraduras inteligentes, torniquetes, etc.).  

Estas funcionalidades se consideran **potenciales mejoras para versiones futuras** y no forman parte del alcance inmediato de la versión 1.0.

---

### 1.5 Fuentes de Información y Referencias

La elaboración de esta **Especificación de Requerimientos de Software (SRS)** se basó en:

- Entrevistas y conversaciones con actores clave (estudiantes, personal de biblioteca y coordinación académica).  
- Revisión de procesos actuales de reserva de salas (manuales o en otras plataformas).  
- Normas internacionales y bibliografía especializada en ingeniería de software y calidad.

**Referencias principales:**

- IEEE Std 830-1998. *Recommended Practice for Software Requirements Specifications*. IEEE, 1998.  
- ISO/IEC 25010:2011. *Systems and software engineering — Systems and software Quality Requirements and Evaluation (SQuaRE) — System and software quality models*.  
- Sommerville, Ian. *Software Engineering*, 10th Edition. Pearson Education, 2015.  
- Pressman, Roger S. *Ingeniería del Software: Un Enfoque Práctico*. McGraw-Hill.  
- Wiegers, Karl E., y Beatty, Joy. *Software Requirements*, 3rd Edition. Microsoft Press.  
- Nielsen, Jakob. *Usability Engineering*. Academic Press, 1994.  
- Documentación y lineamientos internos de la institución sobre uso de espacios físicos y reservas de salas.  