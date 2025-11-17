# Plataforma de Reserva de Salas de Estudio  
**Autor: Khaled Santiago Benavides Obando**

---

## 1. Descripción General del Sistema

La biblioteca universitaria requiere una plataforma que permita a los estudiantes **reservar salas de estudio por hora**, recibir **recordatorios automáticos**, **cancelar reservas**, y ser **bloqueados** si tienen sanciones pendientes.

El sistema permite:

- Consultar disponibilidad en tiempo real.  
- Reservar y cancelar según políticas.  
- Realizar check-in/no-show.  
- Enviar recordatorios.  
- Gestionar usuarios, salas, políticas y auditorías.  

Este proyecto implementa conceptos de:

- Análisis de requerimientos.  
- Diseño UML (clases, componentes, contexto).  
- Arquitectura por capas.  
- Buenas prácticas de ingeniería de software.

---

## 2. Preguntas guía y decisiones de diseño

Esta sección responde a las preguntas clave que dieron origen a los requerimientos funcionales y no funcionales del sistema.

### 2.1 Acceso y autenticación

**Preguntas**
- ¿Cómo acceden los estudiantes al sistema?  
- ¿Cómo proteger las contraseñas?

**Decisiones**
1. Ingreso mediante usuario y contraseña institucional.  
2. Contraseñas cifradas y comunicación HTTPS.

**Requerimientos relacionados:** RF02, RNF04

---

### 2.2 Disponibilidad de salas y reservas

**Preguntas**
- ¿Cómo saben los estudiantes qué salas están libres?  
- ¿Cómo se realiza una reserva?  
- ¿Pueden reservar si tienen sanciones?

**Decisiones**
1. Disponibilidad mostrada en tiempo real.  
2. Flujo: seleccionar sala → fecha → franja → confirmar.  
3. Si hay sanciones, no se permiten reservas nuevas.

**Requerimientos relacionados:** RF03, RF04, RF08

---

### 2.3 Cancelaciones, recordatorios y no-show

**Preguntas**
- ¿Pueden cancelar sus reservas?  
- ¿Cómo se enteran de sus reservas?

**Decisiones**
1. Cancelación con anticipación según reglas.  
2. Recordatorios automáticos antes del horario.  

**Requerimientos relacionados:** RF05, RF06, RF07

---

### 2.4 Administración

**Preguntas**
- ¿Qué pueden hacer los administradores?  
- ¿Quién maneja sanciones?

**Decisiones**
1. Crear, editar y desactivar salas.  
2. Registrar y gestionar sanciones.  

**Requerimientos relacionados:** RF01, RF08, RF11

---

### 2.5 Rendimiento, usabilidad y disponibilidad

**Preguntas**
- ¿Qué tan rápido debe cargar la disponibilidad?  
- ¿Qué tan fácil debe ser usar el sistema?  
- ¿Cuántos usuarios debe soportar?

**Decisiones**
1. Carga de disponibilidad < 3s.  
2. Reserva en menos de 5 clics.  
3. Soporte para al menos 5,000 usuarios sin problemas.

**Requerimientos relacionados:** RNF01–RNF03, RNF07

---

## 3. Requerimientos del Sistema

## 3.1 Requerimientos Funcionales (RF)

### RF01 – Gestionar salas

| **Campo** | **Detalle** |
|-----------|-------------|
| **Identificador** | RF01 |
| **Nombre** | Gestionar salas (crear, editar y desactivar) |
| **Descripción** | El sistema debe permitir al administrador crear nuevas salas, editar información existente y desactivar salas que no estén disponibles temporalmente. |
| **Criterios de aceptación** | 1. Crear salas con datos como nombre, capacidad y recursos.<br>2. Editar información de salas existentes.<br>3. Desactivar salas sin eliminarlas del sistema.<br>4. Notificar cuando una sala está fuera de servicio. |

### RF02 – Gestionar usuarios

| **Campo** | **Detalle** |
|-----------|-------------|
| **Identificador** | RF02 |
| **Nombre** | Gestionar usuarios (registro, login, roles) |
| **Descripción** | El sistema debe permitir registrar usuarios, gestionar el inicio de sesión y asignar roles como estudiante, administrador o bibliotecario. |
| **Criterios de aceptación** | 1. Registro de usuarios con validación de datos.<br>2. Inicio de sesión con credenciales institucionales.<br>3. Asignación de roles y permisos.<br>4. Recuperación de contraseña. |

### RF03 – Consultar disponibilidad de salas

| **Campo** | **Detalle** |
|-----------|-------------|
| **Identificador** | RF03 |
| **Nombre** | Consultar disponibilidad de salas |
| **Descripción** | Los usuarios deben poder visualizar la disponibilidad de salas por fecha, hora y capacidad. |
| **Criterios de aceptación** | 1. Mostrar estados “Disponible/Ocupado”.<br>2. Permitir filtrar por sala, fecha, capacidad o recursos.<br>3. Actualización en tiempo real. |

### RF04 – Realizar reservas por franjas horarias

| **Campo** | **Detalle** |
|-----------|-------------|
| **Identificador** | RF04 |
| **Nombre** | Realizar reservas de salas |
| **Descripción** | El sistema debe permitir a los estudiantes reservar salas en rangos de tiempo disponibles. |
| **Criterios de aceptación** | 1. Selección de sala, fecha y franja.<br>2. Validación de disponibilidad.<br>3. Registro automático de la reserva.<br>4. Envío de confirmación. |

### RF05 – Cancelar o modificar reservas

| **Campo** | **Detalle** |
|-----------|-------------|
| **Identificador** | RF05 |
| **Nombre** | Cancelar o modificar reservas |
| **Descripción** | El usuario debe poder cancelar o modificar sus reservas activas según las políticas establecidas. |
| **Criterios de aceptación** | 1. Cancelación disponible dentro del tiempo permitido.<br>2. Modificación solo si hay horario alterno disponible.<br>3. Notificación automática de cambios. |

### RF06 – Enviar recordatorios

| **Campo** | **Detalle** |
|-----------|-------------|
| **Identificador** | RF06 |
| **Nombre** | Envío de recordatorios (email/SMS/WhatsApp) |
| **Descripción** | El sistema debe enviar recordatorios automáticos antes de la hora de la reserva. |
| **Criterios de aceptación** | 1. Recordatorios configurables (24h, 1h antes).<br>2. Envío por email, SMS o WhatsApp.<br>3. Registro de mensaje enviado. |

### RF07 – Realizar check-in y marcar no-show

| **Campo** | **Detalle** |
|-----------|-------------|
| **Identificador** | RF07 |
| **Nombre** | Check-in y detección de no-show |
| **Descripción** | El sistema debe permitir a los estudiantes realizar check-in y marcar automáticamente como no-show si no se presentan. |
| **Criterios de aceptación** | 1. Check-in disponible desde 10 minutos antes.<br>2. Marcar no-show automáticamente después del tiempo límite.<br>3. Registrar incidencias. |

### RF08 – Bloquear usuarios con sanciones

| **Campo** | **Detalle** |
|-----------|-------------|
| **Identificador** | RF08 |
| **Nombre** | Bloquear usuarios sancionados |
| **Descripción** | El sistema debe bloquear temporalmente a usuarios que acumulen no-shows o infrinjan políticas. |
| **Criterios de aceptación** | 1. Bloqueo automático por reglas del sistema.<br>2. Notificación al usuario sancionado.<br>3. Desbloqueo por administrador. |

### RF09 – Generar reportes

| **Campo** | **Detalle** |
|-----------|-------------|
| **Identificador** | RF09 |
| **Nombre** | Generar reportes de uso y ocupación |
| **Descripción** | El sistema debe generar reportes de uso de salas, ocupación por fecha y estadísticas por usuario. |
| **Criterios de aceptación** | 1. Reportes en PDF/Excel.<br>2. Gráficas de uso por semana/mes.<br>3. Descarga y exportación. |

### RF10 – Administrar políticas del sistema

| **Campo** | **Detalle** |
|-----------|-------------|
| **Identificador** | RF10 |
| **Nombre** | Administrar políticas del sistema |
| **Descripción** | Los administradores deben configurar reglas como duración máxima de reserva, límites diarios o sanciones. |
| **Criterios de aceptación** | 1. Modificación de políticas en panel administrativo.<br>2. Aplicación inmediata.<br>3. Registro de cambios. |

### RF11 – Registrar auditoría de cambios

| **Campo** | **Detalle** |
|-----------|-------------|
| **Identificador** | RF11 |
| **Nombre** | Registro de auditorías |
| **Descripción** | El sistema debe almacenar un historial de acciones críticas realizadas por los usuarios administrativos. |
| **Criterios de aceptación** | 1. Registrar creación, edición y eliminación de datos.<br>2. Guardar usuario, fecha y acción realizada.<br>3. Permitir consulta del log de auditoría. |

---

## 3.2 Requerimientos No Funcionales (RNF)

### RNF01 – Rendimiento en operaciones críticas

| **Campo** | **Detalle** |
|-----------|-------------|
| **Identificador** | RNF01 |
| **Nombre** | p95 < 800 ms en operaciones críticas |
| **Descripción** | El sistema debe responder en menos de 800 ms (percentil 95) para las operaciones críticas como inicio de sesión, consulta de disponibilidad, creación, modificación y cancelación de reservas, así como check-in. |
| **Criterios de aceptación** | 1. En pruebas de carga, el p95 de tiempo de respuesta para operaciones críticas es < 800 ms.<br>2. Las pruebas se realizan con una carga equivalente al escenario objetivo de uso.<br>3. No se presentan tiempos de respuesta > 2 s de forma sostenida en operaciones críticas. |

### RNF02 – Disponibilidad del sistema

| **Campo** | **Detalle** |
|-----------|-------------|
| **Identificador** | RNF02 |
| **Nombre** | Disponibilidad 99.5% anual |
| **Descripción** | La plataforma debe estar disponible al menos el 99.5% del tiempo durante el año, excluyendo ventanas de mantenimiento planificadas. |
| **Criterios de aceptación** | 1. El tiempo de inactividad no planificado no debe superar el 0.5% anual.<br>2. Se debe registrar y monitorear el uptime del sistema.<br>3. Las ventanas de mantenimiento deben ser notificadas previamente a los usuarios. |

### RNF03 – Escalabilidad

| **Campo** | **Detalle** |
|-----------|-------------|
| **Identificador** | RNF03 |
| **Nombre** | Sistema escalable hasta 10,000 reservas/mes |
| **Descripción** | La solución debe soportar como mínimo 10,000 reservas mensuales sin degradación significativa del rendimiento. |
| **Criterios de aceptación** | 1. En pruebas de carga con volumen de 10,000 reservas/mes simuladas, los tiempos de respuesta se mantienen dentro de RNF01.<br>2. La arquitectura permite agregar recursos sin cambios drásticos en el código.<br>3. La base de datos soporta el volumen de datos sin errores ni bloqueos. |

### RNF04 – Seguridad

| **Campo** | **Detalle** |
|-----------|-------------|
| **Identificador** | RNF04 |
| **Nombre** | Cifrado de datos y control de acceso por roles |
| **Descripción** | El sistema debe proteger la información mediante cifrado y un esquema de control de acceso basado en roles. |
| **Criterios de aceptación** | 1. Todo el tráfico entre cliente y servidor viaja sobre HTTPS/TLS.<br>2. Las contraseñas se almacenan cifradas/hasheadas siguiendo buenas prácticas.<br>3. El acceso a funcionalidades está restringido según roles (estudiante, administrador, bibliotecario).<br>4. El acceso a datos sensibles se registra en auditoría. |

### RNF05 – Observabilidad y monitoreo

| **Campo** | **Detalle** |
|-----------|-------------|
| **Identificador** | RNF05 |
| **Nombre** | Monitoreo con métricas y trazas distribuidas |
| **Descripción** | La plataforma debe exponer métricas y trazas que permitan monitorear el estado del sistema y diagnosticar problemas. |
| **Criterios de aceptación** | 1. El sistema expone métricas de rendimiento, errores y uso.<br>2. Existen logs estructurados para las operaciones clave.<br>3. Las peticiones pueden rastrearse end-to-end mediante IDs de correlación o trazas distribuidas. |

### RNF06 – Despliegue

| **Campo** | **Detalle** |
|-----------|-------------|
| **Identificador** | RNF06 |
| **Nombre** | Despliegue en contenedores |
| **Descripción** | La aplicación debe empaquetarse y desplegarse en contenedores para facilitar portabilidad y replicación. |
| **Criterios de aceptación** | 1. La aplicación se ejecuta correctamente dentro de un contenedor (por ejemplo, Docker).<br>2. La configuración del entorno se maneja mediante variables de entorno.<br>3. El despliegue en diferentes entornos utiliza las mismas imágenes de contenedor. |

### RNF07 – Accesibilidad y responsividad

| **Campo** | **Detalle** |
|-----------|-------------|
| **Identificador** | RNF07 |
| **Nombre** | Interfaz accesible y responsiva |
| **Descripción** | La interfaz de usuario debe ser accesible y adaptarse correctamente a diferentes tamaños de pantalla (móvil, tablet, escritorio). |
| **Criterios de aceptación** | 1. La interfaz se visualiza correctamente en móvil, tablet y escritorio.<br>2. Se cumplen lineamientos básicos de accesibilidad.<br>3. El sistema es usable mediante teclado para las acciones principales. |

### RNF08 – Buenas prácticas de datos

| **Campo** | **Detalle** |
|-----------|-------------|
| **Identificador** | RNF08 |
| **Nombre** | Cumplimiento de buenas prácticas de datos |
| **Descripción** | El sistema debe gestionar los datos respetando buenas prácticas de privacidad, integridad y conservación. |
| **Criterios de aceptación** | 1. Se define política de retención y eliminación de datos.<br>2. Los respaldos de base de datos se realizan de forma periódica y verificada.<br>3. Los datos utilizados para analítica o reportes masivos se anonimizan cuando corresponda. |

---

## 4. Historias de Usuario

### HU01 – Iniciar sesión

| **Campo** | **Detalle** |
|------------------|-------------|
| **Identificador** | HU01 |
| **Nombre**        | Iniciar sesión para gestionar reservas |
| **Descripción**   | Como estudiante, quiero iniciar sesión utilizando mis credenciales institucionales para poder gestionar mis reservas dentro de la plataforma. |
| **Criterios de aceptación** | 1. El sistema debe validar credenciales institucionales.<br>2. El sistema debe permitir recuperación de contraseña.<br>3. El sistema debe mostrar mensajes de error claros si las credenciales son incorrectas.<br>4. El inicio de sesión debe redirigir al panel principal del estudiante. |
| **Mockups** | — |

### HU02 – Ver disponibilidad de salas

| **Campo** | **Detalle** |
|------------------|-------------|
| **Identificador** | HU02 |
| **Nombre**        | Ver disponibilidad de salas |
| **Descripción**   | Como estudiante, quiero visualizar la disponibilidad de las salas para poder seleccionar una opción adecuada según mi necesidad. |
| **Criterios de aceptación** | 1. El sistema debe mostrar todas las salas disponibles con horarios actualizados.<br>2. El estudiante debe poder filtrar por fecha, capacidad y recursos.<br>3. El sistema debe marcar visualmente horarios ocupados y libres.<br>4. La información debe actualizarse en tiempo real. |
| **Mockups** | — |

### HU03 – Reservar una sala

| **Campo** | **Detalle** |
|------------------|-------------|
| **Identificador** | HU03 |
| **Nombre**        | Reservar una sala |
| **Descripción**   | Como estudiante, quiero reservar una sala y recibir una confirmación inmediata para asegurar mi espacio. |
| **Criterios de aceptación** | 1. El sistema debe permitir seleccionar sala, fecha y horario disponible.<br>2. El sistema debe validar que el estudiante no tenga reservas simultáneas.<br>3. El sistema debe generar un comprobante o mensaje de confirmación.<br>4. La reserva debe registrarse automáticamente en la agenda del sistema. |
| **Mockups** | — |

### HU04 – Cancelar una reserva

| **Campo** | **Detalle** |
|------------------|-------------|
| **Identificador** | HU04 |
| **Nombre**        | Cancelar una reserva |
| **Descripción**   | Como estudiante, quiero cancelar una reserva para liberar la sala y evitar sanciones. |
| **Criterios de aceptación** | 1. El estudiante debe poder ver sus reservas activas.<br>2. El sistema debe permitir cancelar siempre que se haga dentro del tiempo permitido.<br>3. El sistema debe liberar automáticamente la sala.<br>4. El sistema debe notificar la cancelación por pantalla o correo. |
| **Mockups** | — |

---

## 5. Mapa de Historias de Usuario (USM)

El mapa de historias de usuario organiza las funcionalidades principales desde la perspectiva del **estudiante** y agrupa las HU existentes.

### 5.1 Vista general

| Actividad principal        | Épica / Subtarea             | Historias de Usuario asociadas |
|---------------------------|------------------------------|---------------------------------|
| Acceder al sistema        | Autenticación                | HU01 – Iniciar sesión           |
| Explorar opciones         | Consultar disponibilidad     | HU02 – Ver disponibilidad de salas |
| Reservar una sala         | Gestión de reservas          | HU03 – Reservar una sala        |
| Gestionar mis reservas    | Cancelación / modificación   | HU04 – Cancelar una reserva     |


---

## 6. Escenarios de Calidad

*(Mantener los que ya tienes: rendimiento, seguridad, usabilidad, disponibilidad.)*

---

## 7. Arquitectura del Sistema

### 7.1 Modelo de Arquitectura de 3 Capas

- **Presentación:** React, Vite  
- **Lógica / Servicios:** Spring Boot  
- **Datos:** MongoDB  

### 7.2 Vistas de Arquitectura

- **Vista funcional:** Diagrama de componentes  
- **Vista de contexto:** Diagrama de contexto  
- **Vista conceptual:** Diagrama de clases  
- **Vista de desarrollo:** Estructura del backend  
- **Vista de despliegue:** Docker + servidor + BD  

---

## 8. Diagramas del Sistema

### 8.1 Diagrama de Clases

![Diagrama de Clases Diseño de Software](https://github.com/user-attachments/assets/ac1b5fe6-71e3-4b34-84e3-5a3ff65c135c)


### 8.2 Diagrama de Componentes

![Diagrama de componetes Diseño de Software](https://github.com/user-attachments/assets/f8efb0ed-f869-4294-8320-b1e4727f0634)


### 8.3 Diagrama de Contexto

![Context Diagram Template](https://github.com/user-attachments/assets/91ea9fda-d05d-4e8a-850c-676034e76470)


### 8.4 Diagrama de Despliegue (Mermaid)

```mermaid
graph TB
  subgraph Usuario
    U[Estudiante/Admin/Bibliotecario]
  end

  subgraph Frontend
    FE[React+TS (Vite) <br/> Nginx/Static Hosting]
  end

  subgraph Backend
    API[Spring Boot 3<br/>REST API /api/**]
    NTFY[Servicio de Notificaciones]
  end

  subgraph Datos
    DB[(MongoDB)]
    LOGS[(Logs/Métricas)]
  end

  U --> FE --> API
  API --> DB
  API --> NTFY
  API --> LOGS


9. Conclusiones

El sistema cumple con las necesidades de la biblioteca universitaria al ofrecer una plataforma robusta, escalable y orientada al usuario final, con soporte para reservas, disponibilidad, notificaciones, sanciones y administración completa.






