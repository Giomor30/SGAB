# 04 – Análisis de Riesgos

Acá listo los riesgos que más me preocupan para SGAB: tipo, qué tan probables son, el impacto y qué haría para mitigarlos. Al final va una matriz para tener la foto general.

---

## 1. Que pidan cosas nuevas todo el tiempo (scope creep)

| Aspecto | Detalle |
|--------|--------|
| **Tipo** | Proyecto / alcance |
| **Descripción** | Que una vez que arranqué, me pidan más funcionalidades o que cambien de opinión sin darme más tiempo o recursos. |
| **Probabilidad** | Alta |
| **Impacto** | Alto: me atraso, trabajo de más y pierdo el foco. |
| **Mitigación** | Dejar el alcance bien documentado (está en 05_alcance.md), anotar las peticiones nuevas y clasificarlas como “v2” o “fuera de alcance”; no asumir cambios sin hablarlo con quien corresponda. |

---

## 2. No tener claro quién puede hacer qué (permisos y roles)

| Aspecto | Detalle |
|--------|--------|
| **Tipo** | Técnico / requisitos |
| **Descripción** | Que no definamos bien quién puede hacer qué: por ejemplo si un docente puede borrar calificaciones ya publicadas o solo el admin. |
| **Probabilidad** | Media |
| **Impacto** | Alto: termino rehaciendo login y permisos y puedo dejar agujeros de seguridad. |
| **Mitigación** | Armar una matriz de permisos (rol, acción, recurso) antes de programar, validarla con la institución y diseñar el módulo de usuarios con eso desde el inicio. |

---

## 3. Perder o dañar datos de calificaciones

| Aspecto | Detalle |
|--------|--------|
| **Tipo** | Técnico / operativo |
| **Descripción** | Por un bug, fallo de base de datos o mal manejo de transacciones que se pierdan o corrompan calificaciones. |
| **Probabilidad** | Baja |
| **Impacto** | Muy alto: se afecta la integridad académica y la confianza en el sistema. |
| **Mitigación** | Usar transacciones en la base de datos, respaldos automáticos y probar bien el guardado y la recuperación de calificaciones; tener documentado cómo restaurar si pasa algo. |

---

## 4. Que quien valida o prueba no tenga tiempo (institución / cliente)

| Aspecto | Detalle |
|--------|--------|
| **Tipo** | Organizativo |
| **Descripción** | Que la persona que tiene que validar requisitos o probar el sistema no tenga tiempo o no responda, y se trabe todo. |
| **Probabilidad** | Media |
| **Impacto** | Medio: me quedo bloqueado o las iteraciones se alargan. |
| **Mitigación** | Dejar acordado desde el inicio uno o dos contactos y plazos de respuesta; tener hitos de revisión por escrito; seguir con tareas que no dependan de esa validación mientras tanto. |

---

## 5. Subestimar la interfaz y la usabilidad

| Aspecto | Detalle |
|--------|--------|
| **Tipo** | Estimación |
| **Descripción** | Pensar que “son solo pantallas” y dedicar poco a diseño, mensajes claros y consistencia; al final la interfaz queda confusa o hay que rehacer. |
| **Probabilidad** | Media |
| **Impacto** | Medio: más horas al final y que los usuarios no quieran usarla. |
| **Mitigación** | Ya incluí en la estimación un bloque de interfaz y navegación (03_estimacion.md); definir al menos un flujo principal por rol y no descuidar la usabilidad que definí en 02. |

---

## Matriz de riesgos

Acá resumo probabilidad e impacto. Los que están más arriba y a la derecha son los que más me preocupan.

| Riesgo | Probabilidad | Impacto | Prioridad |
|--------|--------------|---------|-----------|
| Cambios frecuentes de requisitos | Alta | Alto | **Alta** |
| Falta de claridad en permisos y roles | Media | Alto | **Alta** |
| Pérdida o corrupción de datos de calificaciones | Baja | Muy alto | **Alta** |
| Poca disponibilidad del cliente | Media | Medio | **Media** |
| Subestimación de interfaz y usabilidad | Media | Medio | **Media** |

```
        Impacto →
         Bajo    Medio   Alto   Muy alto
Prob. ↑
Alta      -       -      [1]       -
Media     -     [4][5]   [2]       -
Baja      -       -       -      [3]
```

*[1] Scope creep  [2] Permisos/roles  [3] Pérdida de datos  [4] Disponibilidad cliente  [5] Subestimación UI*

Los de prioridad alta los tengo que atender desde la planeación (alcance, permisos, respaldos). Los de prioridad media los voy monitoreando y mitigando con acuerdos y sin subestimar la parte de interfaz.
