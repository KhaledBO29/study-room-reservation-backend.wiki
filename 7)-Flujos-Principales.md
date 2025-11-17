## 7. Flujos Principales

Los siguientes flujos describen, a alto nivel, las operaciones centrales del sistema desde la perspectiva de los distintos actores (estudiantes y administradores) y su interacción con la plataforma.

---

### 7.1 Flujo de Reserva de Sala

Este flujo describe el proceso estándar mediante el cual un **estudiante** realiza la reserva de una sala de estudio.

1. El **estudiante** inicia sesión en el sistema utilizando sus credenciales institucionales.
2. El estudiante accede al módulo de **disponibilidad de salas** y consulta las salas por fecha y franja horaria.
3. El sistema muestra las salas disponibles, permitiendo aplicar filtros (por ejemplo: capacidad, recursos, tipo de sala).
4. El estudiante selecciona una sala y una franja horaria disponible.
5. El sistema valida que:
   - La sala se encuentre disponible en la franja seleccionada.
   - El estudiante no tenga reservas simultáneas ni conflictos de horario.
   - El estudiante no posea sanciones activas que impidan nuevas reservas.
6. Si la validación es satisfactoria, el sistema registra la **reserva** y actualiza la disponibilidad de la sala.
7. El sistema muestra un mensaje de confirmación al estudiante e incorpora la reserva en su listado de reservas.
8. El sistema programa el envío de **recordatorios automáticos** previos a la hora de la reserva (según la configuración definida en las políticas).

---

### 7.2 Flujo de Gestión de Salas

Este flujo describe cómo un **administrador** o **personal de biblioteca** administra la información de las salas de estudio.

1. El **administrador** inicia sesión en la plataforma con su cuenta autorizada.
2. Accede al módulo de **gestión de salas**.
3. El administrador puede:
   - Crear nuevas salas, definiendo nombre, capacidad, recursos, ubicación y estado inicial.
   - Editar la información de salas existentes (por ejemplo, actualizar capacidad o recursos disponibles).
   - Cambiar el estado de una sala a `FUERA_DE_SERVICIO` cuando no esté disponible temporalmente.
4. El sistema valida los datos ingresados (campos obligatorios, formatos, rangos de valores, etc.).
5. Una vez validados, el sistema guarda los cambios y actualiza la información visible en el módulo de disponibilidad y reservas.
6. El sistema registra en la entidad de **Auditoría** la acción realizada (alta, modificación o cambio de estado), incluyendo:
   - Usuario que realizó la acción.
   - Fecha y hora.
   - Tipo de operación y sala afectada.

---

### 7.3 Flujo de No-show y Gestión de Sanciones

Este flujo describe cómo el sistema gestiona las inasistencias (**no-show**) y la aplicación de sanciones a los estudiantes.

1. Se alcanza la fecha y hora programada para una **reserva**.
2. Dentro de la ventana de tiempo permitida (por ejemplo, desde 10 minutos antes hasta X minutos después del inicio), el estudiante accede al sistema y realiza el **check-in** de su reserva.
3. El sistema marca la reserva como **asistencia confirmada** cuando el check-in se realiza correctamente dentro del intervalo definido.
4. Si el estudiante no realiza el check-in dentro del tiempo establecido:
   - El sistema marca la reserva como `NO_SHOW`.
5. El sistema registra el no-show en el historial de reservas del estudiante.
6. El sistema verifica si el estudiante acumula un número de no-shows mayor o igual al umbral definido en las políticas del sistema.
7. Si se supera dicho umbral:
   - El sistema crea una **Sanción** asociada al estudiante, indicando el motivo (acumulación de no-shows), la fecha de inicio y la duración de la sanción.
8. Mientras la sanción esté activa:
   - El estudiante no podrá generar nuevas reservas.
   - El sistema mostrará mensajes explicativos cuando intente reservar una sala.
9. Una vez cumplido el periodo de sanción:
   - El sistema actualiza el estado de la sanción (por ejemplo, a `EXPIRADA`).
   - El estudiante recupera la capacidad de generar nuevas reservas según las políticas vigentes.

---
