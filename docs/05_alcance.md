# 05 – Definición del Alcance

Este documento define qué está dentro y qué queda fuera del proyecto SGAB en su versión inicial, las suposiciones que se asumen y un ejemplo de cómo un cambio de alcance (scope creep) impacta el proyecto.

---

## Funcionalidades incluidas

- **Autenticación:** inicio de sesión con usuario y contraseña; sesión por rol (administrador, docente, alumno).
- **Gestión de usuarios:** el administrador puede dar de alta, editar y deshabilitar usuarios y asignar roles.
- **Gestión de alumnos:** alta, edición, baja y listado de alumnos con datos básicos (nombre, identificación, contacto, etc., según lo acordado).
- **Gestión de materias:** alta, edición, baja y listado de materias; asignación de docente(s) a cada materia; consideración de periodos o ciclos académicos básicos.
- **Calificaciones:** el docente puede registrar y editar calificaciones solo para las materias que tiene asignadas; el alumno puede consultar sus propias calificaciones; el administrador puede consultar y, si se define así, editar en casos excepcionales.
- **Consultas y listados:** vistas por alumno (sus materias y calificaciones), por materia (alumnos y calificaciones), y listados básicos para administración.
- **Interfaz web:** pantallas coherentes por rol, menús según permisos, mensajes de error y validaciones básicas en formularios.

Todo lo anterior se considera dentro del alcance para la primera entrega funcional.

---

## Funcionalidades excluidas

- **Integración con LMS** (Moodle, Classroom, etc.): no se desarrolla en esta versión.
- **Single Sign-On (SSO)** o login con redes sociales / institucional: solo usuario y contraseña gestionados en SGAB.
- **App móvil nativa:** el sistema es web; si se accede desde móvil será vía navegador.
- **Reportes avanzados o business intelligence:** solo listados y consultas básicas; no dashboards complejos ni exportación masiva a múltiples formatos en esta fase.
- **Integración con nómina, contabilidad o sistemas de pagos:** fuera de alcance.
- **Histórico completo de auditoría** (quién cambió cada calificación y cuándo): puede quedar como mejora futura; en la versión inicial no es obligatorio.
- **Notificaciones por correo o push** automáticas: no incluidas en el alcance actual.

---

## Suposiciones

- El alcance se cierra con lo descrito en “incluidas” y “excluidas”; cualquier petición nueva se trata como cambio de alcance.
- La institución (o el responsable del proyecto) valida requisitos y prioridades antes de iniciar el desarrollo de cada módulo.
- No se asumen cambios mayores de requisitos sin reestimación de tiempo y, si aplica, de recursos.
- El sistema se considera “en alcance” cuando cumple los flujos descritos en la descripción del proyecto y en los atributos de calidad definidos (seguridad, usabilidad, confiabilidad).

---

## Ejemplo de cambio de alcance y su impacto (scope creep)

**Situación:** En medio del desarrollo, la institución pide que *“los alumnos puedan subir justificantes (PDF) cuando falten a un examen, y que el docente los apruebe o rechace”*.

**Análisis:**

- Es una **funcionalidad nueva**: gestión de documentos, flujo de aprobación, almacenamiento de archivos, permisos sobre “justificantes”. No estaba en las funcionalidades incluidas.
- **Impacto estimado:**
  - Nuevo modelo de datos y almacenamiento de archivos.
  - Pantallas para alumno (subir) y docente (listar, aprobar/rechazar).
  - Reglas de negocio: qué pasa con la calificación si se rechaza el justificante.
  - Más pruebas y posible impacto en seguridad (tipos de archivo, tamaño, malware).
- Si se acepta sin ajustar plazo o esfuerzo: **retraso** en la entrega de lo ya comprometido y **riesgo** de que sigan sumándose más peticiones (“y que envíe un correo cuando lo aprueben”, “y que el admin pueda ver todos los justificantes”, etc.).

**Forma de manejarlo:** Registrar la petición como **fuera de alcance de la versión actual**. Ofrecerla como **fase 2** o ítem de backlog, con una estimación aparte (horas, impacto en cronograma) y decisión explícita de la institución de ampliar plazo o recursos. Así se evita que el proyecto se descontrole por scope creep.

---

## Esquema del ejemplo de scope creep

```
Alcance acordado (v1)
    │
    ├── Usuarios, alumnos, materias, calificaciones, listados
    │
    └── Petición nueva: "Justificantes en PDF + aprobación docente"
                │
                ├── ¿Incluir en v1? → Aumenta tiempo y riesgo
                │
                └── Mejor: registrar como v2 / backlog
                         → Reestimación y nueva decisión
```

En resumen: el alcance de SGAB queda delimitado por este documento. Cualquier ampliación debe ser consciente, documentada y con impacto revisado en estimación y riesgos.
