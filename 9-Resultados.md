# 9 · Resultados

Noventa días del verano 2026 (1 de febrero – 2 de mayo), 36 transformadores
barriales, 1.967 agentes hogar. Todos los experimentos se corrieron con
BehaviorSpace, **30 repeticiones por configuración**, porque la incorporación
de agentes vuelve estocástico al modelo. En total: **780 corridas de 25.920
pasos cada una**, unos 46 minutos con 8 hilos.

---

## 1. Escenarios de temperatura

| Escenario | Cortes barriales | Cortes AT/MT | Días afectados | Nodos que cortan |
|---|---|---|---|---|
| Observado | **14,5 ± 6,6** | 0 | 3 | 14 / 36 |
| **+1,5 °C** | **46,4 ± 10,5** | 0 | 4 | 16 / 36 |
| **+3 °C** | **104,2 ± 18,5** | 0 | 7 | 25 / 36 |

Tres grados multiplican los cortes por **siete**. La respuesta no es lineal
porque la regla de demanda tampoco lo es: por encima de 30,5 °C la demanda
crece cuatro veces más rápido por grado que por debajo.

> ### Las subestaciones de alta tensión no cortan nunca
>
> En ninguna de las 90 corridas. En la entrega de avance decíamos que con +3 °C
> `MT095` cortaba tres veces; con el nivel barrial modelado, los
> transformadores de barrio **caen antes y le retiran la carga de encima**.
>
> El fenómeno no desapareció: **se mudó un escalón más abajo**, que es
> exactamente donde ocurren los apagones reales de La Plata. Es un resultado,
> no un artefacto — y es la razón por la que valía la pena bajar al nivel
> barrial.

---

## 2. Fechas críticas

Todo el verano se juega en cuatro días de febrero.

| Fecha | Observado | +1,5 °C | +3 °C |
|---|---:|---:|---:|
| **03/02 (martes)** | **11,0** | **27,9** | **47,7** |
| 10/02 (martes) | 2,6 | 11,4 | 26,3 |
| 02/02 (lunes) | 0,6 | 5,1 | 16,7 |
| 23/02 (lunes) | 0,3 | 2,1 | 10,2 |
| 20/02 (viernes) | — | — | 0,9 |
| 21/02 (sábado) | — | — | 0,7 |

El 3 de febrero concentra por sí solo entre el **45 %** y el **76 %** de los
cortes según el escenario. Subir la temperatura no reparte el problema entre
más días: **lo concentra y lo profundiza**. Los cuatro días principales son
todos lunes o martes, lo que explica por qué la corrección del tipo de día
(ver [8 · Validación](8-Validacion-y-calibracion)) solo movió el escenario de
+3 °C.

---

## 3. Vulnerabilidad por nodo

El mapa cruza los cortes promedio de cada transformador con sus coordenadas
reales (UTM 21S). Escenario +3 °C, media de 30 corridas.

Los cinco nodos más expuestos:

| Nodo | Cortes (90 días) | Zona | Subestación |
|---|---:|---|---|
| `BT_38-44_19-25` | 11,1 | residencial denso | MT095 |
| `BT_44-51_13-19` | 10,7 | residencial denso | MT095 |
| `BT_60-66_19-25` | 10,6 | residencial denso | MT095 |
| `BT_44-51_19-25` | 10,2 | residencial denso | MT095 |
| `BT_60-66_13-19` | 10,2 | residencial denso | MT095 |

**Los cinco son de la misma zona y cuelgan de la misma subestación.** La
vulnerabilidad no se distribuye de forma uniforme ni decae con la distancia a
la subestación: se concentra en una banda central, mientras que la periferia y
el sector del Parque/Bosque no se desconectan nunca (11 de los 36 nodos no
cortan en ninguna corrida).

> ### Por qué esto es un resultado y no un dato de entrada
>
> En la formulación previa a este trabajo, la demanda se repartía
> proporcionalmente a la cantidad de clientes. Eso fijaba el orden de caída
> **con independencia de la temperatura y de la hora**: el ranking de
> vulnerabilidad era un dato de entrada disfrazado de conclusión.
>
> Con perfiles diferenciados por zona y umbrales individuales, en cambio,
> **diez barrios distintos llegaron a encabezar la caída** a lo largo de las 30
> corridas. El orden dejó de estar decidido de antemano.

---

## 4. Agentes contra fórmula agregada

El resultado metodológicamente más relevante del trabajo. Misma configuración,
+3 °C, las dos formulaciones:

| Formulación | Media | Desvío |
|---|---:|---:|
| Fórmula agregada | 100,3 | ± 2,8 |
| **Agentes** | **102,6** | **± 17,8** |

Predicen prácticamente **el mismo número esperado de cortes**, pero el desvío
del modelo de agentes es **seis veces mayor**. La fórmula agregada predice de
manera estable unos cien cortes; la simulación con agentes recorre un rango de
**71 a 138**.

Para una distribuidora que dimensiona infraestructura, la magnitud relevante no
es la media sino el **peor caso plausible**. Una formulación agregada subestima
sistemáticamente la cola de la distribución, y esa es la justificación central
para haber adoptado un modelo basado en agentes: no cambia el promedio, cambia
lo que puede pasar.

---

## 5. Análisis de sensibilidad

Barridos de un parámetro por vez, con el resto en el caso base.

### `escala` — el reparto de demanda

Representa la fracción de la demanda regional publicada por CAMMESA que se
asigna a la red modelada, dado que el modelo cubre seis subestaciones y la
serie corresponde a toda la concesión.

| Valor | Origen | Cortes |
|---|---|---:|
| 0,40 | — | sin cortes |
| **0,50** | cociente de clientes (196.972 / 400.000) | **≈ 13** |
| 0,61 | techo por potencia instalada | **≈ 194** |

Dentro de la banda declarada los cortes pasan de 13 a ~194: **un factor
quince**. El resultado principal es fuertemente sensible al parámetro peor
fundamentado del modelo. Está declarado explícitamente antes que ser objetado
— ver [6 · Supuestos y límites](6-Supuestos-y-limites).

### Umbral de sobrecarga de los transformadores

| Umbral | Cortes (escenario observado) |
|---|---:|
| 0,90 | 70,2 |
| **1,00** | **14,5** |
| 1,10 | 0,5 |

Bajarlo de 1,00 a 0,90 **multiplica los cortes por cinco**. Es un parámetro de protección y
no un grado de libertad del modelo, pero acota cuánto dependen los resultados
de los valores típicos adoptados.

### Temperatura

La respuesta crece de forma marcadamente convexa: de ~0 cortes en −2 °C a más
de 400 en +6 °C. El codo está justo donde lo pone la regla de demanda, en el
segundo quiebre.

---

## Dónde están los datos

| Archivo | Contenido |
|---|---|
| `resultados/escenario_90_dias.csv` | Los tres escenarios, 30 repeticiones cada uno |
| `resultados/barrido_delta_temp.csv` | Respuesta a la temperatura |
| `resultados/barrido_escala.csv` | Respuesta al reparto de demanda |
| `resultados/barrido_umbral.csv` | Respuesta al umbral de sobrecarga |
| `resultados/barrido_agentes.csv` | Agentes contra fórmula agregada |
| `resultados/fig_vulnerabilidad.py` | Script que genera el mapa |
| `resultados/fig_sensibilidad.py` | Script que genera los barridos |

Ver también: [7 · Cómo correrlo](7-Como-correrlo) ·
[8 · Validación y calibración](8-Validacion-y-calibracion) ·
[10 · El paper](10-El-paper)
