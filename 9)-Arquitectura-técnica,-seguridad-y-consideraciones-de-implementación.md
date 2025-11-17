## Arquitectura técnica, seguridad y consideraciones de implementación

## 9.1 Seguridad

El sistema está diseñado con **protocolos de seguridad** para proteger la información y garantizar el acceso controlado:

- **Autenticación JWT**:  
  Utilizamos **JSON Web Tokens (JWT)** para autenticar a los usuarios. Al iniciar sesión, se genera un token que debe ser enviado con cada solicitud subsiguiente.

- **Autorización por roles**:  
  El acceso a ciertas funcionalidades está restringido por **roles de usuario**:
  - `ESTUDIANTE`: Puede consultar disponibilidad y gestionar sus propias reservas.
  - `ADMINISTRADOR`: Tiene acceso completo para gestionar salas, usuarios, sanciones y reportes.
  - `BIBLIOTECARIO`: Puede gestionar reservas y apoyar en la administración de salas.

- **Control de acceso**:  
  **Spring Security** gestiona el control de acceso a nivel de **endpoint**, asegurando que solo los usuarios con el rol adecuado puedan realizar ciertas acciones.

- **Validación de datos**:  
  Todos los datos de entrada del usuario son validados usando **Bean Validation** (`@Valid`, `@NotNull`, etc.), para garantizar que la información sea correcta y segura antes de procesarla.

- **Comunicaciones seguras**:  
  El sistema **utiliza HTTPS** en producción, asegurando que la información transmitida entre el cliente y el servidor esté cifrada.

---

## 9.2 Backend

En el backend se utilizan **tecnologías y prácticas** que aseguran un rendimiento eficiente y la facilidad de mantenimiento del sistema:

- **Manejo de excepciones**:  
  Utilizamos la anotación **`@ControllerAdvice`** para manejar de forma global cualquier excepción, proporcionando respuestas consistentes en caso de error.

- **DTOs (Data Transfer Objects)**:  
  Se emplean **DTOs** para transferir los datos entre el frontend y el backend, evitando exponer directamente las entidades del sistema.

- **Paginación en consultas**:  
  Para mejorar el rendimiento en las consultas a las bases de datos, especialmente en grandes volúmenes de datos, se aplica **paginación** en los listados de reservas y salas.

- **Índices en la base de datos**:  
  MongoDB usa **índices** en campos clave (como `correo electrónico` del usuario y `fecha` de la reserva), lo que optimiza las consultas.

- **Registro de auditoría**:  
  Todas las acciones críticas, como cambios de estado de reservas o modificaciones en salas, son registradas en los **logs** para garantizar la trazabilidad.

---

## 9.3 Frontend

El frontend está diseñado para ofrecer una **experiencia de usuario intuitiva** y eficiente en todos los dispositivos:

- **Componentes modulares**:  
  Usamos **componentes reutilizables** para formularios, tablas y otros elementos, lo que facilita el mantenimiento y la consistencia en la interfaz.

- **Gestión del estado global**:  
  Utilizamos **Zustand** para gestionar el estado de la aplicación (como el usuario autenticado, reservas, y filtros) de manera centralizada y eficiente.

- **Manejo de errores**:  
  Los **errores** del sistema son gestionados de manera clara y consistente, mostrando mensajes amigables al usuario (ej. cuando no puede hacer una reserva o al llenar un formulario incorrectamente).

- **Diseño responsivo**:  
  La interfaz está construida con **Tailwind CSS**, asegurando que la plataforma sea accesible desde dispositivos móviles, tabletas y escritorios, sin comprometer la usabilidad.

---
