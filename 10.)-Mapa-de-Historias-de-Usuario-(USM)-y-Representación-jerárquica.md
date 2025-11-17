## 10. Mapa de Historias de Usuario (USM)

### 10.1 Vista general

| **Actividad principal**    | **Épica / Subtarea**        | **Historias asociadas** |
|---------------------------|-----------------------------|--------------------------|
| Acceder al sistema        | Autenticación               | HU01 – Iniciar sesión    |
| Explorar opciones         | Consultar disponibilidad    | HU02 – Ver disponibilidad de salas |
| Reservar una sala         | Gestión de reservas         | HU03 – Reservar una sala |
| Gestionar mis reservas    | Cancelación / modificación  | HU04 – Cancelar una reserva |

### 10.2 Representación jerárquica

```text
Estudiante
 ├── Acceder al sistema
 │     └── HU01 – Iniciar sesión
 ├── Explorar opciones
 │     └── HU02 – Ver disponibilidad de salas
 ├── Reservar una sala
 │     └── HU03 – Reservar una sala
 └── Gestionar mis reservas
       └── HU04 – Cancelar una reserva