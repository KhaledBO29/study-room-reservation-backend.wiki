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

#### RF01 – Gestionar salas
*(crear, editar y desactivar)*  
| Campo | Detalle |
|-------|---------|
| **Identificador** | RF01 |
| **Descripción** | Administración de salas por parte del personal autorizado. |
| **Criterios de aceptación** | 1. Crear salas.<br>2. Editar información.<br>3. Desactivar temporalmente.<br>4. Mostrar estado de sala. |

---

#### RF02 – Gestionar usuarios
| Campo | Detalle |
|-------|---------|
| **Identificador** | RF02 |
| **Descripción** | Registro, inicio de sesión, roles. |
| **Criterios de aceptación** | 1. Registro.<br>2. Login.<br>3. Roles.<br>4. Recuperar contraseña. |

---

#### RF03 – Consultar disponibilidad de salas

| Campo | Detalle |
|-------|---------|
| **Descripción** | Mostrar disponibilidad por día, hora y sala. |
| **Criterios** | Actualización en tiempo real, filtros, estados visuales. |

---

#### RF04 – Realizar reservas  
#### RF05 – Cancelar / modificar  
#### RF06 – Recordatorios  
#### RF07 – Check-in / No-show  
#### RF08 – Sanciones  
#### RF09 – Reportes  
#### RF10 – Políticas del sistema  
#### RF11 – Auditoría  

*(Todos ya listos en tu versión final, mantener igual.)*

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





