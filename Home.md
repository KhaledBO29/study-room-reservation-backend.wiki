Autor: Khaled Benavides

1. Descripción General del Sistema

El Sistema de Reserva de Salas de Estudio permite a los estudiantes reservar salas por hora dentro de la biblioteca universitaria.
El sistema gestiona disponibilidad, reservas, cancelaciones, recordatorios automáticos, sanciones por no-show y administración de salas.

Este proyecto implementa conceptos de:

Análisis de requerimientos

Diseño UML (clases, componentes, contexto)

Arquitectura por capas

Buenas prácticas de software

✔️ 2. Requerimientos del Sistema
2.1 Requerimientos Funcionales (RF)

## RF01 – Gestionar salas

| **Campo** | **Detalle** |
|-----------|-------------|
| **Identificador** | RF01 |
| **Nombre** | Gestionar salas (crear, editar y desactivar) |
| **Descripción** | El sistema debe permitir al administrador crear nuevas salas, editar información existente y desactivar salas que no estén disponibles temporalmente. |
| **Criterios de aceptación** | 1. Crear salas con datos como nombre, capacidad y recursos.<br>2. Editar información de salas existentes.<br>3. Desactivar salas sin eliminarlas del sistema.<br>4. Notificar cuando una sala está fuera de servicio. |


## RF02 – Gestionar usuarios

| **Campo** | **Detalle** |
|-----------|-------------|
| **Identificador** | RF02 |
| **Nombre** | Gestionar usuarios (registro, login, roles) |
| **Descripción** | El sistema debe permitir registrar usuarios, gestionar el inicio de sesión y asignar roles como estudiante, administrador o bibliotecario. |
| **Criterios de aceptación** | 1. Registro de usuarios con validación de datos.<br>2. Inicio de sesión con credenciales institucionales.<br>3. Asignación de roles y permisos.<br>4. Recuperación de contraseña. |


## RF03 – Consultar disponibilidad de salas

| **Campo** | **Detalle** |
|-----------|-------------|
| **Identificador** | RF03 |
| **Nombre** | Consultar disponibilidad de salas |
| **Descripción** | Los usuarios deben poder visualizar la disponibilidad de salas por fecha, hora y capacidad. |
| **Criterios de aceptación** | 1. Mostrar estados “Disponible/Ocupado”.<br>2. Permitir filtrar por sala, fecha, capacidad o recursos.<br>3. Actualización en tiempo real. |


## RF04 – Realizar reservas por franjas horarias

| **Campo** | **Detalle** |
|-----------|-------------|
| **Identificador** | RF04 |
| **Nombre** | Realizar reservas de salas |
| **Descripción** | El sistema debe permitir a los estudiantes reservar salas en rangos de tiempo disponibles. |
| **Criterios de aceptación** | 1. Selección de sala, fecha y franja.<br>2. Validación de disponibilidad.<br>3. Registro automático de la reserva.<br>4. Envío de confirmación. |


## RF05 – Cancelar o modificar reservas

| **Campo** | **Detalle** |
|-----------|-------------|
| **Identificador** | RF05 |
| **Nombre** | Cancelar o modificar reservas |
| **Descripción** | El usuario debe poder cancelar o modificar sus reservas activas según las políticas establecidas. |
| **Criterios de aceptación** | 1. Cancelación disponible dentro del tiempo permitido.<br>2. Modificación solo si hay horario alterno disponible.<br>3. Notificación automática de cambios. |


## RF06 – Enviar recordatorios

| **Campo** | **Detalle** |
|-----------|-------------|
| **Identificador** | RF06 |
| **Nombre** | Envío de recordatorios (email/SMS/WhatsApp) |
| **Descripción** | El sistema debe enviar recordatorios automáticos antes de la hora de la reserva. |
| **Criterios de aceptación** | 1. Recordatorios configurables (24h, 1h antes).<br>2. Envío por email, SMS o WhatsApp.<br>3. Registro de mensaje enviado. |


## RF07 – Realizar check-in y marcar no-show

| **Campo** | **Detalle** |
|-----------|-------------|
| **Identificador** | RF07 |
| **Nombre** | Check-in y detección de no-show |
| **Descripción** | El sistema debe permitir a los estudiantes realizar check-in y marcar automáticamente como no-show si no se presentan. |
| **Criterios de aceptación** | 1. Check-in disponible desde 10 minutos antes.<br>2. Marcar no-show automáticamente después del tiempo límite.<br>3. Registrar incidencias. |


## RF08 – Bloquear usuarios con sanciones

| **Campo** | **Detalle** |
|-----------|-------------|
| **Identificador** | RF08 |
| **Nombre** | Bloquear usuarios sancionados |
| **Descripción** | El sistema debe bloquear temporalmente a usuarios que acumulen no-shows o infrinjan políticas. |
| **Criterios de aceptación** | 1. Bloqueo automático por reglas del sistema.<br>2. Notificación al usuario sancionado.<br>3. Desbloqueo por administrador. |


## RF09 – Generar reportes

| **Campo** | **Detalle** |
|-----------|-------------|
| **Identificador** | RF09 |
| **Nombre** | Generar reportes de uso y ocupación |
| **Descripción** | El sistema debe generar reportes de uso de salas, ocupación por fecha y estadísticas por usuario. |
| **Criterios de aceptación** | 1. Reportes en PDF/Excel.<br>2. Gráficas de uso por semana/mes.<br>3. Descarga y exportación. |


## RF10 – Administrar políticas del sistema

| **Campo** | **Detalle** |
|-----------|-------------|
| **Identificador** | RF10 |
| **Nombre** | Administrar políticas del sistema |
| **Descripción** | Los administradores deben configurar reglas como duración máxima de reserva, límites diarios o sanciones. |
| **Criterios de aceptación** | 1. Modificación de políticas en panel administrativo.<br>2. Aplicación inmediata.<br>3. Registro de cambios. |


## RF11 – Registrar auditoría de cambios

| **Campo** | **Detalle** |
|-----------|-------------|
| **Identificador** | RF11 |
| **Nombre** | Registro de auditorías |
| **Descripción** | El sistema debe almacenar un historial de acciones críticas realizadas por los usuarios administrativos. |
| **Criterios de aceptación** | 1. Registrar creación, edición y eliminación de datos.<br>2. Guardar usuario, fecha y acción realizada.<br>3. Permitir consulta del log de auditoría. |


2.2 Requerimientos No Funcionales (RNF)

## RNF01 – Rendimiento en operaciones críticas

| **Campo** | **Detalle** |
|-----------|-------------|
| **Identificador** | RNF01 |
| **Nombre** | p95 < 800 ms en operaciones críticas |
| **Descripción** | El sistema debe responder en menos de 800 ms (percentil 95) para las operaciones críticas como inicio de sesión, consulta de disponibilidad, creación, modificación y cancelación de reservas, así como check-in. |
| **Criterios de aceptación** | 1. En pruebas de carga, el p95 de tiempo de respuesta para operaciones críticas es < 800 ms.<br>2. Las pruebas se realizan con una carga equivalente al escenario objetivo de uso.<br>3. No se presentan tiempos de respuesta > 2 s de forma sostenida en operaciones críticas. |


## RNF02 – Disponibilidad del sistema

| **Campo** | **Detalle** |
|-----------|-------------|
| **Identificador** | RNF02 |
| **Nombre** | Disponibilidad 99.5% anual |
| **Descripción** | La plataforma debe estar disponible al menos el 99.5% del tiempo durante el año, excluyendo ventanas de mantenimiento planificadas. |
| **Criterios de aceptación** | 1. El tiempo de inactividad no planificado no debe superar el 0.5% anual.<br>2. Se debe registrar y monitorear el uptime del sistema.<br>3. Las ventanas de mantenimiento deben ser notificadas previamente a los usuarios. |

## RNF03 – Escalabilidad

| **Campo** | **Detalle** |
|-----------|-------------|
| **Identificador** | RNF03 |
| **Nombre** | Sistema escalable hasta 10,000 reservas/mes |
| **Descripción** | La solución debe soportar como mínimo 10,000 reservas mensuales sin degradación significativa del rendimiento. |
| **Criterios de aceptación** | 1. En pruebas de carga con volumen de 10,000 reservas/mes simuladas, los tiempos de respuesta se mantienen dentro de RNF01.<br>2. La arquitectura permite agregar recursos (horizontal o verticalmente) sin cambios drásticos en el código.<br>3. La base de datos soporta el volumen de datos sin errores ni bloqueos. |

## RNF04 – Seguridad

| **Campo** | **Detalle** |
|-----------|-------------|
| **Identificador** | RNF04 |
| **Nombre** | Cifrado de datos y control de acceso por roles |
| **Descripción** | El sistema debe proteger la información mediante cifrado y un esquema de control de acceso basado en roles. |
| **Criterios de aceptación** | 1. Todo el tráfico entre cliente y servidor viaja sobre HTTPS/TLS.<br>2. Las contraseñas se almacenan cifradas/hasheadas siguiendo buenas prácticas.<br>3. El acceso a funcionalidades está restringido según roles (estudiante, administrador, bibliotecario).<br>4. El acceso a datos sensibles se registra en auditoría. |

## RNF05 – Observabilidad y monitoreo

| **Campo** | **Detalle** |
|-----------|-------------|
| **Identificador** | RNF05 |
| **Nombre** | Monitoreo con métricas y trazas distribuidas |
| **Descripción** | La plataforma debe exponer métricas y trazas que permitan monitorear el estado del sistema y diagnosticar problemas. |
| **Criterios de aceptación** | 1. El sistema expone métricas de rendimiento, errores y uso (ej. a Prometheus u otra herramienta).<br>2. Existen logs estructurados para las operaciones clave.<br>3. Las peticiones pueden rastrearse end-to-end mediante IDs de correlación o trazas distribuidas. |

## RNF06 – Despliegue

| **Campo** | **Detalle** |
|-----------|-------------|
| **Identificador** | RNF06 |
| **Nombre** | Despliegue en contenedores |
| **Descripción** | La aplicación debe empaquetarse y desplegarse en contenedores para facilitar portabilidad y replicación. |
| **Criterios de aceptación** | 1. La aplicación se ejecuta correctamente dentro de un contenedor (por ejemplo, Docker).<br>2. La configuración del entorno (credenciales, URLs) se maneja mediante variables de entorno.<br>3. El despliegue en diferentes entornos (desarrollo, pruebas, producción) utiliza las mismas imágenes de contenedor. |


## RNF07 – Accesibilidad y responsividad

| **Campo** | **Detalle** |
|-----------|-------------|
| **Identificador** | RNF07 |
| **Nombre** | Interfaz accesible y responsiva |
| **Descripción** | La interfaz de usuario debe ser accesible y adaptarse correctamente a diferentes tamaños de pantalla (móvil, tablet, escritorio). |
| **Criterios de aceptación** | 1. La interfaz se visualiza correctamente en resoluciones de móvil, tablet y escritorio.<br>2. Se cumplen lineamientos básicos de accesibilidad (uso de etiquetas, texto alternativo, contraste adecuado).<br>3. El sistema es usable mediante teclado para las acciones principales. |


## RNF08 – Buenas prácticas de datos

| **Campo** | **Detalle** |
|-----------|-------------|
| **Identificador** | RNF08 |
| **Nombre** | Cumplimiento de buenas prácticas de datos |
| **Descripción** | El sistema debe gestionar los datos respetando buenas prácticas de privacidad, integridad y conservación. |
| **Criterios de aceptación** | 1. Se define política de retención y eliminación de datos de reservas y usuarios.<br>2. Los respaldos de base de datos se realizan de forma periódica y verificada.<br>3. Los datos utilizados para analítica o reportes masivos se anonimizan cuando corresponda. |


👤 3. Historias de Usuario

## HU01 – Iniciar sesión

| **Campo**        | **Detalle** |
|------------------|-------------|
| **Identificador** | HU01 |
| **Nombre**        | Iniciar sesión para gestionar reservas |
| **Descripción**   | Como estudiante, quiero iniciar sesión utilizando mis credenciales institucionales para poder gestionar mis reservas dentro de la plataforma. |
| **Criterios de aceptación** | 1. El sistema debe validar credenciales institucionales.<br>2. El sistema debe permitir recuperación de contraseña.<br>3. El sistema debe mostrar mensajes de error claros si las credenciales son incorrectas.<br>4. El inicio de sesión debe redirigir al panel principal del estudiante. |
| **Mockups** | — |


## HU02 – Ver disponibilidad de salas

| **Campo**        | **Detalle** |
|------------------|-------------|
| **Identificador** | HU02 |
| **Nombre**        | Ver disponibilidad de salas |
| **Descripción**   | Como estudiante, quiero visualizar la disponibilidad de las salas para poder seleccionar una opción adecuada según mi necesidad. |
| **Criterios de aceptación** | 1. El sistema debe mostrar todas las salas disponibles con horarios actualizados.<br>2. El estudiante debe poder filtrar por fecha, capacidad y recursos.<br>3. El sistema debe marcar visualmente horarios ocupados y libres.<br>4. La información debe actualizarse en tiempo real. |
| **Mockups** | — |


## HU03 – Reservar una sala

| **Campo**        | **Detalle** |
|------------------|-------------|
| **Identificador** | HU03 |
| **Nombre**        | Reservar una sala |
| **Descripción**   | Como estudiante, quiero reservar una sala y recibir una confirmación inmediata para asegurar mi espacio. |
| **Criterios de aceptación** | 1. El sistema debe permitir seleccionar sala, fecha y horario disponible.<br>2. El sistema debe validar que el estudiante no tenga reservas simultáneas.<br>3. El sistema debe generar un comprobante o mensaje de confirmación.<br>4. La reserva debe registrarse automáticamente en la agenda del sistema. |
| **Mockups** | — |


## HU04 – Cancelar una reserva

| **Campo**        | **Detalle** |
|------------------|-------------|
| **Identificador** | HU04 |
| **Nombre**        | Cancelar una reserva |
| **Descripción**   | Como estudiante, quiero cancelar una reserva para liberar la sala y evitar sanciones. |
| **Criterios de aceptación** | 1. El estudiante debe poder ver sus reservas activas.<br>2. El sistema debe permitir cancelar siempre que se haga dentro del tiempo permitido.<br>3. El sistema debe liberar automáticamente la sala.<br>4. El sistema debe notificar la cancelación por pantalla o correo. |
| **Mockups** | — |



🧪 4. Criterios de Aceptación

CA01 – Una reserva solo se confirma si la franja está libre y el estudiante no tiene sanciones.

CA02 – Una cancelación solo es válida dentro de la ventana permitida.

CA03 – El sistema envía recordatorios automáticos antes de la reserva.

CA04 – Sin check-in en X minutos → no-show y posible sanción.

CA05 – Los reportes se generan con filtros por sala/fecha.

🔎 5. Escenarios de Calidad

Rendimiento durante aperturas de franja.

Resiliencia si fallan las notificaciones.

Seguridad mediante cifrado y roles.

Evolución del sistema agregando nuevos canales de envío.

Escalabilidad con múltiples sedes.

Observabilidad en trazas y logs.

🗺️ 6. Mapa de Historias de Usuario
1. Reservar Sala
   - Ver salas
   - Filtrar por recursos
   - Seleccionar fecha y franja
   - Confirmar reserva

2. Cancelar/Modificar
   - Ver mis reservas
   - Seleccionar reserva
   - Cancelar o cambiar franja

3. Recordatorios y Check-in
   - Programar recordatorio
   - Recibir notificación
   - Realizar check-in

4. Administración
   - Gestionar salas
   - Configurar políticas
   - Exportar reportes

🧩 7. Modelo de Arquitectura (3 Capas)
1. Presentación (Frontend)

Interfaz web/móvil

Reserva / Cancelación / Check-in

Panel administrador

2. Lógica de Negocio (Backend / API)

Servicios: usuarios, salas, reservas, sanciones, notificaciones, reportes

3. Datos (Base de Datos)

Entidades: Usuario, Sala, Reserva, Sanción, Notificación, Auditoría

🖼️ 8. Diagramas del Sistema

A continuación, se incluyen las imágenes que proporcionaste integradas en la wiki.

📘 8.1 Diagrama de Clases

![Diagrama de Clases Diseño de Software](https://github.com/user-attachments/assets/668726ca-7ae4-4d5e-9dc9-6aa0cfcf140d)

🧱 8.2 Diagrama de Componentes

![Diagrama de componetes Diseño de Software](https://github.com/user-attachments/assets/5e3eda94-7118-4d25-89ad-81360ac204a6)

🌐 8.3 Diagrama de Contexto

![Context Diagram Template](https://github.com/user-attachments/assets/183af1f2-d57f-4db5-8e3d-861f15d38c61)

📂 9. Modelo de Datos (Resumen)

Usuario(id, nombre, email, rol, estado)

Sala(id, nombre, capacidad, ubicación, características, horarios)

Reserva(id, usuarioID, salaID, inicio, fin, estado)

Sancion(id, usuarioID, motivo, fechaInicio, fechaFin)

Notificación(id, destinatario, mensaje, fechaEnvio)

Auditoría(id, actor, acción, fecha, detalle)

🚀 10. Conclusión

Esta wiki documenta completamente tu sistema:
✔ arquitectura
✔ casos de uso
✔ requerimientos
✔ diagramas UML
✔ funcionamiento interno