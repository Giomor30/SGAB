# 01 – Descripción del Proyecto

## Objetivo del sistema

Con **SGAB** lo que busco es centralizar la parte académica de un centro educativo en un solo sistema. Que se pueda:

- Llevar el registro y los datos de **alumnos**.
- Administrar **materias** (asignaturas, planes de estudio).
- Cargar y consultar **calificaciones** por alumno y materia.
- Gestionar **usuarios** y quién puede hacer qué (roles y acceso).

Así se reduce el trabajo a mano, se evitan inconsistencias y tanto docentes como administración pueden ver el estado académico sin andar buscando en varios lados.

## Usuarios principales

| Usuario | Descripción | Necesidad principal |
|--------|-------------|----------------------|
| **Administrador** | Personal de secretaría o sistemas | Alta/baja de alumnos, materias y usuarios; configuración del sistema. |
| **Docente** | Profesor que imparte materias | Consultar alumnos, cargar y modificar calificaciones de sus materias. |
| **Alumno** | Estudiante inscrito | Consultar sus propias calificaciones y datos académicos (solo lectura). |

## Problema que resuelve

En muchos lugares la información académica está en hojas de cálculo, Word o en varios sistemas. Eso trae:

- **Duplicación y errores**: los mismos datos en varios lados o que no coinciden.
- **Que no se sabe quién cambió qué**: no hay trazabilidad.
- **Pérdida de tiempo**: buscar en varios archivos y armar reportes a mano.

SGAB junta todo en un solo sistema web, con roles claros, para que cada quien vea y haga solo lo que le corresponde y la información sea consistente.

## Suposiciones iniciales

- Lo pensé para **un solo centro** (una institución o sede), no para muchas a la vez.
- El login es **usuario y contraseña**; por ahora no contemplo SSO ni login con redes sociales.
- Las **calificaciones** son numéricas (o una escala que defina la institución) y los periodos (trimestres, semestres) ya están definidos.
- En esta versión no integro con nómina, contabilidad ni con Moodle u otras plataformas (LMS).
- Es **web**: se usa desde el navegador, en red interna o internet según donde se suba.

---

## Diagrama de contexto

Acá puse el sistema SGAB en el centro y a los que interactúan con él alrededor.

```
                    +------------------+
                    |   Administrador  |
                    +--------+---------+
                             |
                             | gestiona alumnos, materias, usuarios
                             v
    +-----------+      +-----+-----+      +-----------+
    |  Alumno   |<---->|   SGAB    |<---->|  Docente  |
    +-----------+      | (sistema) |      +-----------+
         |             +-----+-----+            |
         |                   |                  |
         | consulta          |                  | consulta alumnos,
         | calificaciones    |                  | carga/edita calificaciones
         | y datos           |                  |
         v                   v                  v
    [ Solo lectura ]   [ Base de datos ]   [ Por materia ]
```

- **Administrador**: configura todo, da de alta alumnos, materias y usuarios.
- **Docente**: ve alumnos y carga o edita calificaciones solo de sus materias.
- **Alumno**: solo consulta sus propias calificaciones y datos.

Si más adelante hago el diagrama en Draw.io u otra herramienta, lo puedo subir en `diagrams/contexto.png` y referenciarlo acá.
