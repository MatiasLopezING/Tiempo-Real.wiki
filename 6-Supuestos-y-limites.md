# 6 · Supuestos y límites

Lo que es hipótesis nuestra y no dato. Están todos acá a propósito: en una
defensa conviene decirlos antes de que los pregunten.

## 1 · El reparto de la demanda (`escala` = 0,50)

La demanda que publica CAMMESA es de **toda la concesión de EDELAP**. El
modelo solo representa 6 subestaciones. `escala` es la fracción de esa demanda
regional que se le asigna a la red modelada.

Hay dos anclas y miden cosas distintas:

| Ancla | Cuenta | Valor | Qué es |
|---|---|---|---|
| Clientes | 196.972 / ~400.000 | **0,49** | **estimación** |
| Capacidad | 382,5 MW / 625 MW | 0,61 | **techo**, no estimación |

La primera estima qué porción de demanda corresponde a esos clientes. EDELAP
declara unos 400.000 usuarios en toda la concesión (El Día, agosto de 2026).

La segunda no estima nada: dice que por encima de 0,61 las 6 subestaciones
quedan sobrecargadas sí o sí en el pico, porque su potencia instalada
(402,7 MVA, o 382,5 MW a factor de potencia 0,95) no alcanza para más.

**Se adopta 0,50**, el ancla de clientes redondeada al paso del deslizador. Es
el único valor atado a una cantidad medida. El rango **0,50 – 0,61** queda como
banda de sensibilidad y los resultados conviene presentarlos como banda.

**Y es el parámetro al que el modelo es más sensible.** El barrido sobre los
noventa días lo deja a la vista: los cortes barriales crecen de forma
explosiva dentro de la propia banda declarada.

| `escala` | Cortes barriales en 90 días (media de 30) |
|---|---|
| 0,40 | 0,0 |
| 0,45 | 0,6 |
| **0,50** | **12,9** |
| 0,55 | 64,7 |
| 0,60 | 194,1 |
| 0,65 | 650,5 |
| 0,70 | 2.081,3 |

Entre 0,50 y 0,60 hay un factor 15. Es decir que **el resultado principal
depende fuertemente del parámetro peor justificado del modelo**, y eso hay que
decirlo antes que preguntarlo. La defensa honesta es que 0,50 no se eligió para
que diera lindo: es el cociente de clientes, el único de los dos anclajes que
estima algo.

## 2 · La capacidad de los nodos de alta tensión

La capa oficial de AT/AT publica ubicación, no potencia. Se estima como la
**suma de la de sus hijos**. Es una hipótesis.

## 3 · La topología barrial es sintética

Este es el supuesto más importante que agregó el nivel barrial, y choca de
frente con el discurso del resto del trabajo.

Para las 6 subestaciones AT/MT vale la frase "no inventamos la red, la bajamos
del Estado": nodos, líneas y jerarquía salen del visor de la Secretaría de
Energía. **Un escalón más abajo eso ya no es cierto.** Los 36 nodos barriales
son una subdivisión plausible del casco urbano, no un dato:

- La grilla es de **6×6 cuadrantes entre avenidas**, elegida por nosotros.
- Cada barrio se cuelga de `MT093` o `MT095` por **cercanía euclidiana**, no
  siguiendo las líneas reales, que a ese nivel no están publicadas.
- Los perfiles por zona (microcentro, residencial denso, residencial medio,
  Parque/Bosque) son una caracterización nuestra del uso del suelo.

Lo que **sí** es dato, y se conserva de forma exacta, son los totales:

| | Clientes | kVA |
|---|---|---|
| MT093 (17 nodos) | 55.018 | 101.829 |
| MT095 (19 nodos) | 73.863 | 117.114 |
| **Casco urbano** | **128.881** | **218.943** |
| Resto de la red (4 MT externas) | 68.091 | — |
| **Total** | **196.972** | — |

La media ponderada del `factor_aa` da **1,0000**: la heterogeneidad por zona
redistribuye, no agrega ni quita demanda agregada.

La lectura correcta es entonces: el modelo barrial no dice *qué transformador
de la calle 7 se va a cortar*, dice **cómo se distribuye el estrés dentro de la
red cuando la demanda deja de repartirse de forma uniforme**.

## 4 · El orden de caída ya no es fijo (resuelto)

Hasta la entrega de avance, la demanda se repartía proporcional a `clientes`, y
el factor de carga de cada nodo era `clientes_i / pot_i` por un mismo número.
Ese cociente no cambiaba con la temperatura ni con la hora, así que el ranking
de vulnerabilidad estaba decidido antes de apretar `go` y **tres de los seis
nodos no podían caerse nunca**.

Los perfiles por zona y los hogares como agentes lo rompieron. Medido sobre 30
corridas del 03/02/2026 con +3 °C:

- **En modo fórmula** el ranking **ya depende de la temperatura**: a 22 °C el
  tercer grupo más exigido es `residencial_medio` de MT095, y a 41 °C lo supera
  `residencial_denso` de MT093 por su mayor `factor_aa` (1,05 contra 0,90).
  Cortan 14 nodos: los 8 `residencial_denso` de MT095 juntos en el tick 143
  (11:55 h) y 6 de `microcentro` de MT093 en el tick 159.
- **En modo agentes**, **10 barrios distintos** llegaron a caer primeros a lo
  largo de las 30 corridas. El más frecuente, `BT_44-51_13-19`, encabezó 7 de
  30. La variabilidad de los umbrales individuales rompe el empate
  determinista.

> Al leer `orden_caida_30_corridas.csv`: la columna de veces que cada barrio
> cayó primero **suma 33 sobre 30 corridas**, porque cuando dos barrios caen en
> el mismo tick se cuentan los dos.

Las caídas tempranas siguen concentradas en `residencial_denso` (MT095) y
`microcentro` (MT093), que es lo esperable: el golpe de los aires pega donde
hay hogares.

## 5 · El período no cubre el invierno

Los datos van de febrero a mayo, con un mínimo de 7,3 °C. El efecto de
calefacción existe —el BIC lo detecta en 13 y 17 °C— pero se deja afuera a
propósito: el proyecto estudia olas de calor.

## 6 · La rama caliente se apoya en seis días

Arriba de 34 °C hay 6 días, todos de febrero. La pendiente caliente vale entre
**4,19 y 4,71 %/°C** según cuál se saque. Arriba de 37,8 °C no hay datos y la
tabla extrapola con esa pendiente.

## 7 · El tope de simultaneidad del 85 %

El modelo nunca enciende más del 85 % del parque de aires a la vez. Ese tope
**no actúa en ninguno de los escenarios estudiados**: en la curva estática
recién empieza a morder entre 43,5 y 44 °C, y el día más caluroso del período
con +3 °C llega a 40,8 °C.

Importa porque de ahí se desprende que, con los valores por defecto, los
factores se cancelan y **la demanda total en MW no depende del parámetro
`0,90 eq/cliente`** — solo cambia la cantidad estimada de equipos. Esa
afirmación vale mientras la temperatura no supere los ~43,7 °C; en un escenario
de +6 °C dejaría de valer.

## 8 · La penetración de aire acondicionado (0,90 eq/cliente)

El valor de referencia es **0,90 equipos por cliente**, pensado como ~75 % de
penetración por 1,2 equipos.

La última estadística oficial disponible es la **ENGHo 2017–2018 del INDEC**, y
da **47,1 % de tenencia de aire acondicionado a nivel nacional urbano** (61,7 %
en el quintil de mayores ingresos; ~92 % de equipamiento de refrigeración en el
GBA, incluyendo ventiladores). O sea que **esa fuente no respalda literalmente
el 75 %** y no hay que citarla como si lo hiciera.

El 0,90 se adopta igual, declarándolo como parámetro de referencia para 2026,
por tres razones: ocho años de crecimiento del parque desde 2017, que el casco
urbano de La Plata es zona densa de ingresos medio-altos, y que `clientes`
incluye comercios y oficinas además de viviendas. Y, como dice el punto 7, con
los valores por defecto no altera la demanda total en MW.

## 9 · La temperatura es horaria

Se repite en las 12 muestras de 5 minutos. Si el modelo corre con paso de 5
minutos, la temperatura es la misma durante 12 ticks. No es un problema —la
demanda térmica no cambia en 5 minutos— pero conviene saberlo al leer los
gráficos.

## 10 · La fuente de la temperatura no está documentada

La API de CAMMESA no devuelve temperatura para EDELAP, así que la columna se
cruzó con una fuente externa y el script del cruce no se conservó. Tampoco se
puede reproducir la descarga: la API ya no sirve el histórico de febrero.

Lo que sí está verificado es que las dos series corresponden al mismo período,
con tres pruebas independientes. Ver
[2 · Datos y limpieza](2-Datos-y-limpieza).

Queda averiguar la fuente y dejarla escrita, y corregir la presentación
inicial, que la atribuye al Servicio Meteorológico Nacional.

## 11 · La demanda incluye todo

No solo residencial: hay comercio e industria. Atribuir el crecimiento térmico
enteramente a los aires domésticos es una simplificación.

---

## Lo que falta, en orden

1. ~~Correr los noventa días.~~ **Hecho.** 780 corridas en tres escenarios y
   tres barridos, 30 repeticiones cada punto. Las primeras corridas tenían un
   sesgo —trataban los 91 días como hábiles, y 26 son fin de semana— corregido
   con el reporter `finde-ahora?`, que deduce el tipo de día de la fecha.
   Rehacerlas bajó los cortes de +3 °C un 13 %, de 120,3 a **104,2 ± 18,5**.
2. ~~Los hogares como agentes.~~ **Hecho.** ~1.967 agentes con umbral
   individual e histéresis. La validación contra la curva de CAMMESA da
   **R² = 0,9896 ± 0,0033** sobre 30 semillas (RMSE 4,74 ± 0,74 MW sobre un
   pico de 275 MW, ~1,7 %) y **RMSE 0,74 ± 0,23 puntos porcentuales** en la
   curva estática de 20 a 44 °C.
3. **Las tres salidas.** Frecuencia de falla por nodo y fechas críticas:
   **hechas**. Falta el mapa de vulnerabilidad barrial, que se arma sobre esas
   dos.
4. ~~Los escenarios a futuro.~~ **Hechos**, con 30 repeticiones cada uno
   porque con agentes el modelo dejó de ser determinista. Vale la pena
   reportar que agentes y fórmula agregada dan la **misma media** (102,6 contra
   100,3) pero con un desvío **seis veces mayor** (17,8 contra 2,8): el modelo
   de agentes no cambia cuántos cortes se esperan, cambia cuánto pueden variar.
5. ~~Bajar un nivel.~~ **Hecho.** 36 nodos barriales MT/BT en el casco urbano.
   Ver el supuesto 3 sobre qué parte de eso es dato y qué parte es nuestra.
