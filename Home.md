# Simulación de apagones eléctricos en el AMBA y La Plata

Modelo de simulación basada en agentes, en NetLogo, sobre la red de distribución
eléctrica real de la concesión de EDELAP. Responde una pregunta concreta:

> ¿Cuánto margen le queda a la red de La Plata frente a una ola de calor,
> y qué pasa con ese margen si la temperatura sube?

**Sistemas de Tiempo Real** — Ingeniería en Computación, UNLP, 2026.
Álvarez David · Báez Ezequiel · Giacoia Pedro · López Matías.

---

## El resultado, en una línea

Sobre los **noventa días del verano 2026**, con los 36 transformadores
barriales y los hogares como agentes, 30 repeticiones por escenario:

| Escenario | Cortes barriales | Cortes en AT/MT | Días afectados |
|---|---|---|---|
| Tal cual pasó | **14,5 ± 6,6** | 0 | 3 |
| **+1,5 °C** | **46,4 ± 10,5** | 0 | 4 |
| **+3 °C** | **104,2 ± 18,5** | 0 | 7 |

Tres grados multiplican los cortes por **siete**. Y todo el verano se juega en
cuatro días de febrero: el 03/02 solo concentra entre el 45 % y el 76 % de los
cortes según el escenario.

> **Las subestaciones de alta tensión no cortan nunca.** En la entrega de
> avance decíamos que con +3 °C MT095 cortaba tres veces; con el nivel barrial
> modelado, los transformadores de barrio cortan antes y le sacan la carga de
> encima. El fenómeno no desapareció: **se mudó un escalón más abajo**, que es
> exactamente donde ocurren los apagones reales de La Plata.

---

## Por dónde empezar

| Página | De qué trata |
|---|---|
| [1 · Problema y objetivos](1-Problema-y-objetivos) | Qué se quiere simular y por qué |
| [2 · Datos y limpieza](2-Datos-y-limpieza) | De dónde salen los datos y qué hubo que descartar |
| [3 · Regla temperatura–demanda](3-Regla-temperatura-demanda) | El núcleo del trabajo: cómo se mide el efecto del calor |
| [4 · La red y el grafo](4-La-red-y-el-grafo) | Las subestaciones reales y cómo se conectan |
| [5 · El modelo en NetLogo](5-El-modelo-en-NetLogo) | Arquitectura, reglas físicas y máquina de estados |
| [6 · Supuestos y límites](6-Supuestos-y-limites) | Lo que es hipótesis nuestra y no dato |
| [7 · Cómo correrlo](7-Como-correrlo) | Pasos para reproducir todo desde cero |

Si venís a entender el trabajo, leé 1, 3 y 5 en ese orden: son los que
explican la idea. Si venís a reproducirlo, andá directo a la 7.

---

## Estado

El ciclo de simulación tiene cuatro pasos. Los cuatro funcionan:

| | Paso | Estado |
|---|---|---|
| 1 | Entrada: leer la temperatura del momento | funciona |
| 2 | Reacción: ajustar la demanda de cada nodo | funciona |
| 3 | Evaluación: medir el estrés térmico | funciona |
| 4 | Falla: desconectar por sobrecarga y reponer | funciona |

Y sobre eso, lo que se agregó después de la entrega de avance:

| Qué | Estado |
|---|---|
| Hogares como agentes (~1.967, umbral individual e histéresis) | **hecho**, validado con R² = 0,9896 ± 0,0033 sobre 30 semillas |
| 36 nodos barriales MT/BT en el casco urbano | **hecho**, conservando los 196.972 clientes y los kVA oficiales |
| El orden de caída deja de ser fijo | **resuelto** — ver [supuesto 4](6-Supuestos-y-limites) |
| Los 90 días en tres escenarios, con 30 repeticiones | **hecho** — 780 corridas, 46 min con 8 hilos |
| Frecuencia de falla por nodo | **hecha** — 14, 16 y 25 de 36 nodos según el escenario |
| Fechas críticas de saturación | **hechas** — 3, 4 y 7 días |
| Mapa de vulnerabilidad barrial | pendiente, se arma sobre las dos anteriores |

**Los experimentos de BehaviorSpace viven dentro del `.nlogox`**, así que
cualquiera reproduce las corridas abriendo el modelo. Ver
[7 · Cómo correrlo](7-Como-correrlo).

---

## Fuentes de datos

| Qué | Dónde |
|---|---|
| Demanda eléctrica, cada 5 min | API de CAMMESA, `id_region` 1943 (EDELAP) |
| Temperatura del aire, horaria | Fuente externa sin documentar. [Verificación del cruce](2-Datos-y-limpieza) |
| Subestaciones y líneas | [sig.energia.gob.ar](https://sig.energia.gob.ar/v/) — Secretaría de Energía |
| Tenencia de aire acondicionado | ENGHo 2017–2018, INDEC — ver [supuesto 8](6-Supuestos-y-limites) |
