# 04 – Análisis de Riesgos

A continuación se listan riesgos relevantes para SGAB, su tipo, probabilidad, impacto y una estrategia de mitigación. Al final se resume la información en una matriz de riesgos.

---

## 1. Cambios frecuentes de requisitos (scope creep)

| Aspecto | Detalle |
|--------|--------|
| **Tipo** | Proyecto / alcance |
| **Descripción** | Que la institución o el usuario pida nuevas funcionalidades o cambios de criterio una vez iniciado el desarrollo, sin ajustar plazo o recursos. |
| **Probabilidad** | Alta |
| **Impacto** | Alto: retrasos, esfuerzo extra, posible pérdida de foco. |
| **Mitigación** | Dejar documentado el alcance (incluido en 05_alcance.md), tener un canal para registrar peticiones nuevas y clasificarlas como “v2” o “fuera de alcance actual”; revisar con el responsable antes de asumir cambios. |

---

## 2. Falta de claridad en permisos y roles

| Aspecto | Detalle |
|--------|--------|
| **Tipo** | Técnico / requisitos |
| **Descripción** | Que no quede definido quién puede hacer qué (por ejemplo, si un docente puede borrar calificaciones ya publicadas o solo el administrador). |
| **Probabilidad** | Media |
| **Impacto** | Alto: rework en autenticación y autorización, posibles agujeros de seguridad. |
| **Mitigación** | Escribir una matriz de permisos (rol × acción × recurso) antes de programar; validarla con la institución; implementar los controles desde el primer diseño del módulo de usuarios. |

---

## 3. Pérdida o corrupción de datos de calificaciones

| Aspecto | Detalle |
|--------|--------|
| **Tipo** | Técnico / operativo |
| **Descripción** | Errores de software, fallos de base de datos o mal manejo de transacciones que provoquen pérdida o valores incorrectos en calificaciones. |
| **Probabilidad** | Baja |
| **Impacto** | Muy alto: afecta integridad académica y confianza en el sistema. |
| **Mitigación** | Usar transacciones en la base de datos, respaldos automáticos programados, y pruebas específicas de guardado y recuperación de calificaciones; documentar procedimiento de restauración. |

---

## 4. Poca disponibilidad o experiencia del “cliente” (institución)

| Aspecto | Detalle |
|--------|--------|
| **Tipo** | Organizativo |
| **Descripción** | Que la persona que debe validar requisitos o probar el sistema tenga poco tiempo o no responda a tiempo, retrasando validaciones y entregas. |
| **Probabilidad** | Media |
| **Impacto** | Medio: bloqueos, iteraciones más lentas. |
| **Mitigación** | Acordar de entrada uno o dos puntos de contacto y plazos de respuesta razonables; dejar por escrito hitos de revisión; avanzar en tareas que no dependan de esa validación mientras se espera. |

---

## 5. Subestimación del esfuerzo de interfaz y usabilidad

| Aspecto | Detalle |
|--------|--------|
| **Tipo** | Estimación |
| **Descripción** | Asumir que “solo son pantallas” y dedicar poco tiempo a diseño, mensajes claros y consistencia, lo que lleva a una interfaz confusa o a retrabajos. |
| **Probabilidad** | Media |
| **Impacto** | Medio: más horas al final, posible rechazo de los usuarios. |
| **Mitigación** | Incluir desde la estimación un bloque explícito de interfaz y navegación (como en 03_estimacion.md); definir al menos un flujo principal por rol y respetar criterios de usabilidad acordados en 02_calidad_software.md. |

---

## Matriz de riesgos

Se representa la **probabilidad** (eje vertical) y el **impacto** (eje horizontal). Cuanto más arriba y a la derecha, más prioridad tiene el riesgo.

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

Los riesgos de prioridad alta deben abordarse desde la planeación (alcance, permisos, respaldos y transacciones); los de prioridad media se monitorean y se mitigan con acuerdos y estimación consciente de la interfaz.
