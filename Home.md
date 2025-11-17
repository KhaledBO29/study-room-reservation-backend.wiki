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

### 3.1 Requerimientos Funcionales (RF)

> ## 3.2 Requerimientos No Funcionales (RNF)
> 
> **RNF01 – Rendimiento (p95 < 800 ms)**  
> Las operaciones críticas (login, consulta de disponibilidad, reservar, cancelar, check-in) deben responder en menos de 800 ms (p95).
> 
> **RNF02 – Disponibilidad 99.5% anual**  
> La plataforma debe estar disponible al menos el 99.5% del tiempo, excluyendo mantenimientos planificados.
> 
> **RNF03 – Escalabilidad hasta 10,000 reservas/mes**  
> Soportar como mínimo 10,000 reservas mensuales sin degradación significativa.
> 
> **RNF04 – Seguridad y control de acceso**  
> Uso de HTTPS, contraseñas cifradas y control de acceso basado en roles.
> 
> **RNF05 – Observabilidad y monitoreo**  
> Exponer métricas, logs y trazas para monitoreo y diagnóstico.
> 
> **RNF06 – Despliegue en contenedores**  
> La aplicación debe ejecutarse en contenedores (ej. Docker) y usar variables de entorno.
> 
> **RNF07 – Interfaz accesible y responsiva**  
> La UI debe adaptarse a móvil, tablet y escritorio, siguiendo lineamientos básicos de accesibilidad.
> 
> **RNF08 – Buenas prácticas de datos**  
> Políticas de retención, respaldos periódicos y anonimización cuando aplique.


---

### 3.2 Requerimientos No Funcionales (RNF)

Mantener tu bloque actual, está perfecto:

- RNF01 – Rendimiento p95 < 800 ms  
- RNF02 – Disponibilidad 99.5%  
- RNF03 – Escalabilidad a 10,000 reservas/mes  
- RNF04 – Seguridad  
- RNF05 – Observabilidad  
- RNF06 – Despliegue en contenedores  
- RNF07 – Responsividad  
- RNF08 – Buenas prácticas de datos  

*(Todo ya está redactado correctamente.)*

---

## 4. Historias de Usuario

*(Mantener las 4 HU existentes: HU01–HU04)*

- HU01 – Iniciar sesión  
- HU02 – Ver disponibilidad  
- HU03 – Reservar  
- HU04 – Cancelar  

Cada una incluye criterios de aceptación en tablas.

---

## 5. Mapa de Historias de Usuario (USM)

Estudiante
├── Autenticación
│ └── HU01 Iniciar sesión
├── Consultar disponibilidad
│ └── HU02 Ver disponibilidad
├── Reservar
│ └── HU03 Reservar sala
└── Gestionar reservas
└── HU04 Cancelar reserva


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






