# 05 – Definición del Alcance

Acá defino qué entra y qué no en esta primera versión de SGAB, qué estoy asumiendo y un ejemplo de cómo un pedido nuevo (scope creep) puede afectar el proyecto.

---

## Funcionalidades incluidas

- **Autenticación:** login con usuario y contraseña; la sesión depende del rol (administrador, docente, alumno).
- **Gestión de usuarios:** el admin puede dar de alta, editar y deshabilitar usuarios y asignar roles.
- **Gestión de alumnos:** alta, edición, baja y listado con datos básicos (nombre, identificación, contacto, etc., lo que se acuerde).
- **Gestión de materias:** alta, edición, baja y listado; asignar docente(s) a cada materia; periodos o ciclos académicos básicos.
- **Calificaciones:** el docente carga y edita calificaciones solo de sus materias; el alumno consulta las suyas; el admin puede consultar y, si se define, editar en casos excepcionales.
- **Consultas y listados:** ver por alumno (sus materias y calificaciones), por materia (alumnos y notas), y listados básicos para administración.
- **Interfaz web:** pantallas coherentes por rol, menús según permisos, mensajes de error entendibles y validaciones básicas.

Todo eso es lo que considero dentro del alcance para la primera versión que funcione.

---

## Funcionalidades excluidas

- **Integración con LMS** (Moodle, Classroom, etc.): no va en esta versión.
- **Single Sign-On (SSO)** o login con redes sociales: solo usuario y contraseña dentro de SGAB.
- **App móvil nativa:** es web; si entran desde el celular es por el navegador.
- **Reportes muy avanzados o business intelligence:** solo listados y consultas básicas; nada de dashboards complejos ni exportar a mil formatos por ahora.
- **Integración con nómina, contabilidad o pagos:** fuera de alcance.
- **Auditoría completa** (quién cambió cada calificación y cuándo): puede ser para después; en la v1 no lo tengo como obligatorio.
- **Notificaciones por correo o push** automáticas: no las incluí en este alcance.

---

## Suposiciones

- Lo que está en “incluidas” y “excluidas” cierra el alcance; cualquier pedido nuevo es cambio de alcance.
- La institución (o quien lleve el proyecto) valida requisitos y prioridades antes de que arranque con cada módulo.
- No asumo cambios grandes sin volver a estimar tiempo y, si toca, recursos.
- Considero que estoy “en alcance” cuando se cumplen los flujos de la descripción del proyecto y los atributos de calidad (seguridad, usabilidad, confiabilidad).

---

## Ejemplo de cambio de alcance y su impacto (scope creep)

**Situación:** En medio del desarrollo me piden que *“los alumnos puedan subir justificantes en PDF cuando falten a un examen, y que el docente los apruebe o rechace”*.

**Qué pasa si lo tomo así nomás:**

- Es **algo nuevo**: subida de archivos, flujo de aprobación, dónde guardar los PDFs, permisos. No estaba en lo que incluí.
- **Impacto:** tendría que sumar modelo de datos para archivos, pantallas para que el alumno suba y el docente liste/apruebe/rechace, definir qué pasa con la calificación si rechazan el justificante, y más pruebas (tipo de archivo, tamaño, etc.). Si lo acepto sin ajustar plazo, me atraso con lo que ya prometí y es fácil que después pidan “y que mande un correo cuando lo aprueben”, “y que el admin vea todos los justificantes”, etc.

**Cómo lo manejaría:** Anotar la petición como **fuera de alcance de esta versión**. Proponerla como **fase 2** o ítem de backlog, con una estimación aparte y que la institución decida si amplían plazo o recursos. Así no se desarma el proyecto por ir sumando cosas sobre la marcha.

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

En resumen: el alcance de SGAB queda acotado en este documento. Si en algún momento se quiere ampliar, tiene que ser una decisión consciente, documentada y viendo el impacto en tiempo y riesgos.
