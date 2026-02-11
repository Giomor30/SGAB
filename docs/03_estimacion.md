# 03 – Estimación del Proyecto

## Suposiciones de la estimación

- Se asume **un desarrollador** trabajando de forma individual (o un equipo pequeño que reparte módulos).
- La estimación se hace en **horas-persona** para desarrollo, sin incluir reuniones institucionales ni gestión de infraestructura externa.
- Se considera un sistema web **típico** (backend + frontend + base de datos), sin integraciones complejas ni requisitos de alta concurrencia en esta fase.
- No se incluyen horas de despliegue en producción ni formación a usuarios en esta estimación inicial; pueden sumarse después.
- Los tiempos suponen que ya existe un **entorno de desarrollo** configurado (IDE, repositorio, acceso a servidor o entorno local).

---

## Descomposición funcional (módulos)

El proyecto se divide en los siguientes bloques lógicos:

| Módulo | Descripción breve |
|--------|--------------------|
| **Autenticación y usuarios** | Login, roles (admin, docente, alumno), alta/baja de usuarios, gestión de contraseñas. |
| **Gestión de alumnos** | CRUD de alumnos, datos básicos, posible relación con materias o grupos. |
| **Gestión de materias** | CRUD de materias (asignaturas), asignación de docentes, periodos. |
| **Calificaciones** | Registro de calificaciones por alumno y materia, restricción por rol (docente solo sus materias), consulta para alumnos. |
| **Reportes y consultas** | Vistas/listados por alumno, por materia, boletas o resúmenes básicos. |
| **Interfaz y navegación** | Diseño común, menús por rol, mensajes de error y validaciones en pantalla. |

---

## Estimación de esfuerzo (horas-persona)

| Módulo | Horas estimadas | Notas |
|--------|-----------------|--------|
| Autenticación y usuarios | 24–32 | Login, sesión, roles, pantallas de usuarios. |
| Gestión de alumnos | 16–20 | CRUD y listados. |
| Gestión de materias | 16–20 | CRUD, asignación de docentes. |
| Calificaciones | 24–32 | Lógica por rol, validaciones, persistencia. |
| Reportes y consultas | 12–16 | Listados, filtros, posible exportación básica. |
| Interfaz y navegación | 16–24 | Layout, menús, mensajes, consistencia. |
| **Total** | **108–144 h** | Aproximado para una primera versión funcional. |

La suma da un rango de **108 a 144 horas-persona**. En una jornada de 6 horas útiles por día, equivale aproximadamente a **3–4 semanas** de trabajo concentrado para una persona.

---

## Nivel de incertidumbre

- **Media-alta.** Es una estimación inicial sin diseño técnico detallado. Los factores que más pueden variar el esfuerzo son: complejidad real de permisos por rol, cantidad de pantallas que pida la institución, y si se exigen reportes o exportaciones más elaborados.
- Se recomienda revisar la estimación al tener definidos los flujos de pantalla (wireframes o listado de casos de uso) y al elegir la tecnología (framework, base de datos).

La tabla y los rangos anteriores son una base para planificar; no reemplazan una estimación refinada cuando el alcance esté cerrado.
