# Sistema de Reserva de Salas de Estudio

## 1. Descripción General

El Sistema de Reserva de Salas de Estudio es una plataforma para la biblioteca universitaria que permite a los **estudiantes** reservar salas de estudio por hora, **consultar disponibilidad en tiempo real**, recibir **recordatorios automáticos**, **cancelar o modificar reservas** y gestionar **sanciones por no-show**.  

Los **administradores/bibliotecarios** pueden gestionar salas, usuarios, políticas de uso, reportes y auditorías del sistema.

---

## 2. Arquitectura del Sistema

### Backend – Java Spring Boot

- **Framework:** Spring Boot 3.x  
- **Lenguaje:** Java 17  
- **Base de datos:** MongoDB  
- **Seguridad:** Spring Security con JWT  
- **Build tool:** Maven  
- **Patrón:** Arquitectura en capas  
  - Controlador → Servicio → Repositorio → Dominio  

### Frontend – React

- **Framework:** React 18 con TypeScript  
- **Estado:** Zustand  
- **Estilos:** Tailwind CSS  
- **Routing:** React Router DOM  
- **HTTP Client:** Axios  