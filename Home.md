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

RF01 – Gestionar salas (crear, editar, desactivar).

RF02 – Gestionar usuarios (registro, login, roles).

RF03 – Consultar disponibilidad de salas.

RF04 – Realizar reservas por franjas horarias.

RF05 – Cancelar o modificar reservas.

RF06 – Enviar recordatorios (email/SMS/WhatsApp).

RF07 – Realizar check-in y marcar no-show automático.

RF08 – Bloquear usuarios con sanciones.

RF09 – Generar reportes de uso y ocupación.

RF10 – Administrar políticas del sistema.

RF11 – Registrar auditoría de cambios.

2.2 Requerimientos No Funcionales (RNF)

RNF01 – p95 < 800 ms en operaciones críticas.

RNF02 – Disponibilidad 99.5% anual.

RNF03 – Sistema escalable hasta 10,000 reservas/mes.

RNF04 – Cifrado de datos y control de acceso por roles.

RNF05 – Monitoreo con métricas y trazas distribuidas.

RNF06 – Despliegue en contenedores.

RNF07 – Interfaz accesible y responsiva.

RNF08 – Cumplimiento de buenas prácticas de datos.

👤 3. Historias de Usuario

HU01 – Como estudiante, quiero iniciar sesión para gestionar mis reservas.

HU02 – Como estudiante, quiero ver disponibilidad para elegir una sala adecuada.

HU03 – Como estudiante, quiero reservar una sala y recibir confirmación.

HU04 – Como estudiante, quiero cancelar una reserva para liberar el cupo.

HU05 – Como estudiante, quiero recibir recordatorios antes de mi reserva.

HU06 – Como estudiante, quiero hacer check-in para evitar sanciones.

HU07 – Como administrador, quiero configurar salas y horarios.

HU08 – Como administrador, quiero gestionar políticas y restricciones.

HU09 – Como bibliotecario, quiero ver la agenda del día.

HU10 – Como administrador, quiero generar reportes de uso.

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