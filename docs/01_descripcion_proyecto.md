# 01 – Descripción del Proyecto

## Objetivo del sistema

El **Sistema de Gestión Académica Básico (SGAB)** tiene como objetivo centralizar y simplificar la administración académica en un centro educativo. El sistema debe permitir:

- Gestionar el registro y datos de **alumnos**.
- Administrar **materias** (asignaturas, planes de estudio).
- Registrar y consultar **calificaciones** por alumno y materia.
- Gestionar **usuarios** del sistema (roles, acceso).

Con ello se busca reducir trabajo manual, evitar inconsistencias y dar visibilidad tanto a docentes como a administración sobre el estado académico.

## Usuarios principales

| Usuario | Descripción | Necesidad principal |
|--------|-------------|----------------------|
| **Administrador** | Personal de secretaría o sistemas | Alta/baja de alumnos, materias y usuarios; configuración del sistema. |
| **Docente** | Profesor que imparte materias | Consultar alumnos, cargar y modificar calificaciones de sus materias. |
| **Alumno** | Estudiante inscrito | Consultar sus propias calificaciones y datos académicos (solo lectura). |

## Problema que resuelve

En muchos centros educativos la información académica se maneja en hojas de cálculo, documentos o sistemas dispersos. Esto genera:

- **Duplicación y errores**: datos repetidos o contradictorios.
- **Falta de trazabilidad**: no queda claro quién modificó qué y cuándo.
- **Tiempo perdido**: búsquedas manuales y reportes hechos a mano.

SGAB unifica alumnos, materias, calificaciones y usuarios en un solo sistema web, con roles definidos, para que cada actor acceda solo a lo que necesita y la información sea consistente y auditable.

## Suposiciones iniciales

- El sistema se usará en un **único centro educativo** (una institución o sede).
- Los usuarios se autenticarán con **usuario y contraseña**; no se contempla (en esta fase) SSO ni integración con redes sociales.
- Las **calificaciones** son numéricas o equivalentes (escala definida por la institución); se asume que el periodo de evaluación (trimestres, semestres) está predefinido.
- No se requiere integración con sistemas de nómina, contabilidad ni plataformas de aprendizaje (LMS) en esta versión inicial.
- Se asume un **entorno web** accesible desde navegador en red interna o internet, según despliegue.

---

## Diagrama de contexto

El siguiente esquema muestra al **sistema SGAB** como una caja central y a los actores externos que interactúan con él.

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

- **Administrador**: configura el sistema, da de alta alumnos, materias y usuarios.
- **Docente**: ve alumnos y carga/edita calificaciones de las materias que imparte.
- **Alumno**: solo consulta sus propias calificaciones y datos académicos.

Opcionalmente se puede añadir una imagen del diagrama en `diagrams/contexto.png` (por ejemplo generada con Draw.io) haciendo referencia a ella desde este documento.
