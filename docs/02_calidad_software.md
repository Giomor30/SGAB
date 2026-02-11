# 02 – Calidad del Software

En SGAB la calidad no se reduce a “que funcione”; debe garantizarse que el sistema sea seguro, fácil de usar y confiable. A continuación se definen tres atributos de calidad prioritarios, por qué importan en este proyecto y qué ocurre si no se cumplen.

---

## 1. Seguridad

**Qué significa aquí:** Que solo los usuarios autorizados accedan a la información que les corresponde. Un alumno no debe ver calificaciones de otros ni modificar las propias; un docente solo debe editar las materias que imparte; el administrador puede gestionar todo, pero las acciones deben quedar registradas.

**Justificación:** SGAB maneja datos personales y académicos sensibles. Una fuga o modificación indebida de calificaciones afecta la integridad académica y puede tener consecuencias legales (protección de datos). La seguridad es condición necesaria para que la institución confíe en el sistema.

**Consecuencias de no cumplirla:** Acceso no autorizado a calificaciones o datos de alumnos, suplantación de identidad (por ejemplo, un alumno modificando sus notas), pérdida de confianza de la institución y posibles sanciones por incumplimiento de normativa de privacidad.

---

## 2. Usabilidad

**Qué significa aquí:** Que administradores, docentes y alumnos puedan cumplir sus tareas sin necesidad de capacitación extensa. Las pantallas deben ser claras, las acciones frecuentes accesibles en pocos clics y los mensajes de error comprensibles.

**Justificación:** Los usuarios son personas con poco tiempo y, en muchos casos, sin perfil técnico. Si el sistema es confuso o lento, se generarán errores (por ejemplo, cargar calificaciones en la materia equivocada), rechazo al uso y vuelta a procesos manuales, anulando el beneficio del sistema.

**Consecuencias de no cumplirla:** Aumento de errores al ingresar datos, quejas constantes, necesidad de soporte adicional y riesgo de que el sistema quede en desuso o se use a medias, manteniendo duplicidad con hojas de cálculo u otros medios.

---

## 3. Confiabilidad

**Qué significa aquí:** Que el sistema esté disponible cuando se necesite y que los datos almacenados sean correctos y consistentes. No se pierden calificaciones al guardar, no aparecen pantallas en blanco sin explicación y, en caso de fallo, se puede recuperar un estado coherente.

**Justificación:** Las calificaciones son la base de actas, certificados y decisiones académicas. Si el sistema falla en momentos críticos (cierre de periodos, entrega de boletas) o si se corrompen datos, el daño operativo y de credibilidad es alto.

**Consecuencias de no cumplirla:** Pérdida o corrupción de calificaciones, indisponibilidad en plazos de cierre de evaluaciones, necesidad de trabajo correctivo manual y desconfianza en el sistema, lo que obliga a mantener respaldos paralelos en otros formatos.

---

## Resumen

| Atributo      | Prioridad en SGAB | Riesgo si no se cumple        |
|---------------|-------------------|-------------------------------|
| Seguridad     | Alta              | Fuga de datos, fraude académico |
| Usabilidad    | Alta              | Errores de uso, abandono del sistema |
| Confiabilidad | Alta              | Pérdida de datos, indisponibilidad |

Estos tres atributos deben tenerse en cuenta desde el diseño y la estimación del proyecto, no como añadidos al final. En las siguientes fases (estimación, riesgos y alcance) se verá cómo impactan en el esfuerzo y en las decisiones de alcance.
