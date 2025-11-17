## 3. Requerimientos del Sistema

### 3.1 Requerimientos Funcionales (RF)

| **ID** | **Nombre**                              | **Descripción** |
|--------|-----------------------------------------|-----------------|
| RF01   | Gestionar salas                         | Crear, editar, desactivar y administrar salas de estudio con datos como nombre, capacidad y recursos. |
| RF02   | Gestionar usuarios                      | Registrar usuarios, iniciar sesión y asignar roles (ESTUDIANTE, ADMINISTRADOR, BIBLIOTECARIO). |
| RF03   | Consultar disponibilidad de salas       | Listar disponibilidad de salas filtrando por fecha, hora, capacidad y recursos. |
| RF04   | Realizar reservas por franjas horarias  | Permitir a los estudiantes reservar salas en horarios disponibles. |
| RF05   | Cancelar o modificar reservas           | Permitir cancelar o modificar reservas activas dentro de las políticas definidas. |
| RF06   | Enviar recordatorios                    | Enviar recordatorios automáticos previos a la reserva (correo/notificación). |
| RF07   | Check-in y no-show                      | Permitir realizar check-in y marcar automáticamente no-show si el estudiante no se presenta. |
| RF08   | Bloquear usuarios con sanciones         | Restringir nuevas reservas a usuarios con sanciones o múltiples no-shows. |
| RF09   | Generar reportes de uso y ocupación     | Generar reportes de uso de salas, ocupación y estadísticas por usuario. |
| RF10   | Administrar políticas del sistema       | Configurar reglas como duración máxima, límites diarios y sanciones. |
| RF11   | Registrar auditoría de cambios          | Registrar acciones administrativas críticas en un log de auditoría. |

---

### 3.2 Requerimientos No Funcionales (RNF)

| **ID** | **Nombre**                              | **Descripción** |
|--------|-----------------------------------------|-----------------|
| RNF01  | Rendimiento en operaciones críticas     | p95 < 800 ms para login, consulta de disponibilidad, creación, modificación y cancelación de reservas y check-in. |
| RNF02  | Disponibilidad del sistema              | Disponibilidad mínima del 99.5% anual, excluyendo mantenimiento planificado. |
| RNF03  | Escalabilidad                           | Soportar al menos 10,000 reservas mensuales sin degradación significativa. |
| RNF04  | Seguridad y control de acceso           | Uso de HTTPS, contraseñas hasheadas y control de acceso por roles (RBAC). |
| RNF05  | Observabilidad y monitoreo              | Métricas, logs estructurados y trazas distribuidas para diagnóstico. |
| RNF06  | Despliegue en contenedores              | Empaquetar la aplicación en contenedores (Docker) con configuración por variables de entorno. |
| RNF07  | Interfaz accesible y responsiva         | UI usable en móvil, tablet y escritorio, cumpliendo lineamientos básicos de accesibilidad. |
| RNF08  | Buenas prácticas de datos               | Políticas de retención, backups periódicos y anonimización cuando aplique. |

---