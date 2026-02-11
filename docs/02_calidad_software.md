# 02 – Calidad del Software

Para mí la calidad en SGAB no es solo “que corra”; tiene que ser seguro, fácil de usar y confiable. Acá van los tres atributos que considero más importantes, por qué los elegí y qué pasa si no se cumplen.

---

## 1. Seguridad

**Qué entiendo por seguridad acá:** Que cada quien vea solo lo que le toca. Un alumno no puede ver las calificaciones de otros ni cambiar las suyas; un docente solo edita sus materias; el admin puede gestionar todo pero que quede registro de lo que hace.

**Por qué lo puse:** SGAB maneja datos personales y calificaciones. Si se filtra algo o alguien modifica notas que no debe, se pierde la confianza y además puede haber temas legales de protección de datos. Sin seguridad la institución no va a querer usar el sistema.

**Si no se cumple:** Podría haber acceso a datos ajenos, que un alumno intente cambiar sus notas, que se pierda la confianza en el sistema y hasta sanciones si no se cuida la privacidad.

---

## 2. Usabilidad

**Qué entiendo por usabilidad acá:** Que admin, docentes y alumnos puedan hacer su trabajo sin tener que hacer un curso primero. Pantallas claras, lo que más usan a mano en pocos clics y mensajes de error que se entiendan.

**Por qué lo puse:** La mayoría no es técnico y tiene poco tiempo. Si el sistema es confuso o lento, van a equivocarse (por ejemplo cargar notas en la materia que no es), se van a frustrar y van a seguir usando Excel o lo de siempre. Se pierde el sentido de tener el sistema.

**Si no se cumple:** Más errores al cargar datos, quejas, tener que estar dando soporte todo el tiempo y que al final no lo usen o lo usen a medias, siguiendo con hojas aparte.

---

## 3. Confiabilidad

**Qué entiendo por confiabilidad acá:** Que cuando lo necesiten esté disponible y que lo que se guarda no se pierda ni se corrompa. Que al guardar calificaciones no desaparezcan, que no salgan pantallas en blanco sin decir nada y que si algo falla se pueda recuperar.

**Por qué lo puse:** Las calificaciones son la base de actas, boletas y decisiones. Si el sistema se cae justo cuando cierran el periodo o se pierden datos, el problema es grave y la gente deja de confiar.

**Si no se cumple:** Se pueden perder o dañar calificaciones, que no entren cuando más lo necesitan, tener que corregir todo a mano y que dejen de confiar y sigan guardando todo en otro lado por las dudas.

---

## Resumen

| Atributo      | Prioridad en SGAB | Riesgo si no se cumple        |
|---------------|-------------------|-------------------------------|
| Seguridad     | Alta              | Fuga de datos, fraude académico |
| Usabilidad    | Alta              | Errores de uso, que no lo usen |
| Confiabilidad | Alta              | Pérdida de datos, que no esté disponible |

Estos tres los tengo en cuenta desde el principio, no como algo que se agrega al final. En la estimación, riesgos y alcance se ve cómo impactan en el esfuerzo y en qué decidimos incluir o no.
