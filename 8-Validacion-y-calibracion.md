# 8 · Validación y calibración

Un modelo que no se contrasta contra nada produce números, no resultados. Esta
página reúne las cuatro comprobaciones que se le hicieron al trabajo, en orden
de exigencia creciente, y termina con la que **no se pudo hacer**, que es la
más importante de declarar.

---

## 1. El agregado de agentes contra la curva medida

El criterio se fijó **antes** de correr nada: si el modelo de agentes es
correcto, la suma de 1.967 decisiones individuales tiene que reproducir la
curva de demanda medida. Y esa curva no participó de la construcción de los
agentes: solo se usó para sortear sus umbrales por inversión.

| Prueba | Resultado |
|---|---|
| Día real del 03/02/2026, 288 pasos de 5 min, 30 semillas | **R² = 0,9896 ± 0,0033** |
| Error cuadrático medio | 4,74 ± 0,74 MW sobre un pico de 275,0 MW (**1,7 %**) |
| Curva estática de 20 a 44 °C | error de 0,74 ± 0,23 puntos porcentuales |

> Que el agregado reproduzca la curva no es trivial: cada agente decide solo,
> con su propio umbral y su propia histéresis, sin ver el total. Si la
> distribución de umbrales estuviera mal, el agregado se despegaría justo en el
> tramo caliente, que es donde más agentes conmutan a la vez.

---

## 2. Coherencia interna

La misma configuración (`escala = 0,50`, ΔT = +3 °C) aparece en **tres
experimentos independientes**, armados en momentos distintos y con distintos
barridos alrededor. Dan:

```
104,2    103,0    102,6     cortes barriales
```

Tres estimaciones separadas dentro de **1,6 puntos**. Si alguno de los tres
experimentos tuviera un parámetro mal fijado, la diferencia sería mucho mayor
que el ruido de las 30 repeticiones.

---

## 3. Auditoría del tipo de día

El procedimiento de carga del período completo trataba los 91 días como
**hábiles**, cuando 26 de ellos son fin de semana y la demanda base es menor.
Es el tipo de error que no rompe nada y por eso sobrevive.

| Escenario | Antes de corregir | Después |
|---|---|---|
| +3 °C | 120,3 ± 20,2 | **104,2 ± 18,5** |
| +1,5 °C | dentro del ruido | — |
| Observado | dentro del ruido | — |

Corregirlo bajó los cortes del escenario crítico un **13 %**. Que los otros dos
escenarios no se movieran es consistente, no sospechoso: los días críticos son
todos lunes y martes, así que reclasificar los fines de semana solo puede
afectar al escenario donde la red se cae también fuera de esos días.

El defecto se detectó por dos caminos independientes: el calendario
(el 01/02/2026 fue domingo) y el conteo directo sobre el dataset.

---

## 4. Calibración y verificación fuera de muestra

La prueba más exigente. Para comprobar que la regla de demanda no está
sobreajustada al período que la originó, se la **reestimó sobre un tramo y se la
evaluó sobre otro que el ajuste nunca vio**. Los puntos de quiebre se fijaron,
porque son una decisión estructural, y se reajustaron solo los coeficientes.

| Tramo | MAE (MW) | MAPE (%) | R² |
|---|---|---|---|
| Calibración — 1 feb a 15 mar | 27,6 | 7,3 | 0,711 |
| **Verificación — 16 mar a 2 may** | **33,5** | **10,2** | **0,478** |

El error absoluto medio crece un **21 %** fuera de muestra. La caída del R² es
más llamativa pero menos informativa: el tramo de verificación es otoñal y
tiene mucha menos varianza que explicar, así que el R² baja aunque el error
absoluto apenas se mueva.

### Lo que esta verificación NO cubre

El tramo de abril–mayo alcanza un máximo de **31,3 °C** y solo el **0,7 %** de
sus muestras superan el segundo quiebre.

> **La rama caliente —la que gobierna todos los resultados de este trabajo— no
> puede verificarse contra datos que el período no contiene.** Lo que queda
> validado fuera de muestra es el perfil horario y el tramo tibio.

Esto no es un detalle de método: es la limitación principal del trabajo, está
escrita en negrita en el paper y es la primera línea de trabajos futuros.

> Todos los números de esta página se reproducen corriendo
> `analisis/verificacion_calibracion.py`, que parte del CSV crudo y no depende
> del notebook.
Extender la serie a uno o más veranos completos —sobre todo a episodios de ola
de calor— es lo que permitiría someter esa pendiente a una prueba real en lugar
de extrapolarla.

---

## Resumen

| Comprobación | Qué valida | Veredicto |
|---|---|---|
| Agregado de agentes | Que la población de umbrales esté bien construida | ✅ R² = 0,9896 |
| Coherencia interna | Que los experimentos no tengan parámetros cruzados | ✅ 1,6 puntos de spread |
| Tipo de día | Que el calendario esté bien cargado | ✅ corregido, −13 % |
| Fuera de muestra | Que la regla no esté sobreajustada | ⚠️ válida en el tramo tibio; **sin verificar en el caliente** |

Ver también: [3 · Regla temperatura–demanda](3-Regla-temperatura-demanda) ·
[6 · Supuestos y límites](6-Supuestos-y-limites) · [9 · Resultados](9-Resultados)
