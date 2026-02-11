# 03 – Estimación del Proyecto

## Suposiciones de la estimación

- Estimo como si fuera **una sola persona** desarrollando (o un equipo chico que se reparte módulos).
- Las horas son de **desarrollo**; no metí reuniones con la institución ni montar servidores externos.
- Es un sistema web **normal**: backend, frontend y base de datos, sin integraciones raras ni miles de usuarios a la vez en esta fase.
- Tampoco sumé horas de subir a producción ni de capacitar usuarios; eso se puede agregar después.
- Asumo que ya tengo el **entorno listo** (IDE, repo, donde sea que vaya a correr).

---

## Descomposición funcional (módulos)

Dividí el proyecto en estos bloques para poder estimar mejor:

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

En total me da **108 a 144 horas**. Si trabajo unas 6 horas útiles por día, son más o menos **3 o 4 semanas** concentrado para una persona.

---

## Nivel de incertidumbre

Lo veo con **incertidumbre media-alta** porque es una estimación inicial, sin diseño técnico fino. Lo que más puede mover la aguja: qué tan enredados sean los permisos por rol, cuántas pantallas pidan en realidad y si se suman reportes o exportaciones más heavy.

Cuando tenga los flujos de pantalla más claros (o un listado de casos de uso) y defina la tecnología (framework, base de datos), tendría sentido revisar otra vez las horas. La tabla es una base para planificar, no la verdad absoluta.
