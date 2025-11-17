## 5. Modelo de Dominio

El modelo de dominio describe las principales entidades del sistema y las relaciones entre ellas. A continuación, se presentan las entidades clave de la **Plataforma de Reserva y Control de Salas de Estudio (SRSE)**.

### 5.1 Entidades principales

- **Usuario**
  - Representa a cualquier persona registrada en el sistema.
  - Roles soportados: `ESTUDIANTE`, `ADMINISTRADOR`, `BIBLIOTECARIO`.
  - Se autentica mediante credenciales institucionales.
  - Puede estar asociado a múltiples **Reservas** y **Sanciones**.
  - Sus acciones relevantes (creación, modificación, eliminación de recursos) se registran en la entidad **Auditoría**.

- **Sala**
  - Representa un espacio físico disponible para reserva dentro de la biblioteca.
  - Atributos principales: nombre, capacidad, recursos disponibles (por ejemplo: TV, proyector, pizarras), ubicación y descripción.
  - Estado operativo: `DISPONIBLE`, `OCUPADA`, `FUERA_DE_SERVICIO`.
  - Mantiene una relación uno-a-muchos con **Reserva**, ya que una sala puede tener varias reservas en diferentes fechas y horarios.

- **Reserva**
  - Modela la solicitud de uso de una **Sala** por parte de un **Usuario** (rol estudiante).
  - Se define por: fecha, franja horaria, sala asociada y usuario que la realiza.
  - Estados posibles: `PENDIENTE`, `CONFIRMADA`, `CANCELADA`, `COMPLETADA`, `NO_SHOW`.
  - Participa en el control de cupos por franja horaria y sirve como base para generar estadísticas de uso.

- **Sanción**
  - Representa una medida correctiva aplicada a un **Usuario** (generalmente estudiante).
  - Motivos típicos: acumulación de `NO_SHOW`, uso indebido de la sala, incumplimiento de políticas de uso.
  - Incluye información sobre la fecha de inicio, fecha de fin, motivo y estado de la sanción.
  - Su efecto principal es el **bloqueo temporal** o restricción de nuevas **Reservas** por parte del usuario sancionado.

- **Notificación**
  - Gestiona los mensajes automáticos enviados a los usuarios.
  - Casos de uso: recordatorios de reservas próximas, avisos de cambios o cancelaciones, notificación de sanciones, confirmación de creación o cancelación de reservas.
  - Atributos clave: tipo de notificación, destinatario, contenido, fecha de envío y estado (enviada, pendiente, error).
  - Canal principal: correo electrónico y/o mensajes dentro de la plataforma.

- **Auditoría**
  - Registra las acciones críticas realizadas en el sistema con fines de trazabilidad y control.
  - Ejemplos de acciones: creación/edición/eliminación de **Sala**, cambios de rol de **Usuario**, modificación de **Políticas**, gestión de **Sanciones**.
  - Atributos típicos: usuario que realiza la acción, tipo de operación, recurso afectado, fecha y hora, descripción del cambio.
  - Permite reconstruir el historial de eventos relevantes para soporte, seguridad y cumplimiento de políticas internas.

---
