# 10 · El paper

El entregable final es un paper en el formato de la cátedra: **IEEEtran, 8
páginas, cuerpo en español con resumen bilingüe**. Vive en
`TrabajoFinal/paper/`.

---

## Compilarlo

```bash
cd TrabajoFinal/paper
pdflatex paper
bibtex   paper
pdflatex paper
pdflatex paper
```

Las tres pasadas de `pdflatex` son necesarias: la primera genera las
referencias cruzadas, `bibtex` arma la bibliografía y las dos últimas resuelven
las citas y la numeración de figuras.

> **Las figuras no están en `paper/`.** El `.tex` declara un `\graphicspath` que
> apunta a `../entregables-eze/`, `../analisis/figuras/`, `../resultados/` y
`../Archivo Principal/`, así
> que las imágenes se toman de donde se generan. No hay copias duplicadas y no
> hay que acordarse de sincronizar nada: si se regenera una figura, el paper la
> levanta en la siguiente compilación.

Requisitos: una distribución de LaTeX con `IEEEtran`, `babel` (español),
`siunitx`, `booktabs`, `tikz` y `csquotes`. En TeX Live completo ya están todos.

---

## Estructura

| Sección | Contenido | De dónde sale |
|---|---|---|
| I | Introducción | — |
| II | Recolección de datos | `analisis/` + `Datasets/` + `test/` |
| III | Modelado del sistema | `Archivo Principal/` |
| IV | Validación, calibración y verificación | [página 8](8-Validacion-y-calibracion) |
| V | Resultados | [página 9](9-Resultados) |
| VI | Conclusiones y trabajos futuros | — |

Ocho figuras, seis tablas, 24 referencias.

### Las figuras, una por una

| Fig. | Qué muestra | Script que la genera |
|---|---|---|
| 1 | Serie cruda de demanda y temperatura, con las muestras descartadas | notebook de análisis |
| 2 | Efecto de la hora del día, por tipo de día | `analisis/figuras/fig_regla_demanda.py` |
| 3 | Efecto de la temperatura: los dos tramos y el quiebre | `analisis/figuras/fig_regla_demanda.py` |
| 4 | Los 36 nodos barriales coloreados por zona | `entregables-eze/generar_entregables_eze.py` |
| 5 | Máquina de estados del agente hogar | TikZ, dentro del `.tex` |
| 6 | Validación del agregado de agentes (R²) | `entregables-eze/generar_entregables_eze.py` |
| 7 | Mapa de vulnerabilidad barrial | `resultados/fig_vulnerabilidad.py` |
| 8 | Barridos de sensibilidad | `resultados/fig_sensibilidad.py` |

Todas se regeneran con un `python <script>`; ninguna se editó a mano.

---

## Detalles de formato que cuestan tiempo

Están resueltos en el `.tex`, pero conviene saber por qué están ahí:

- **`babel` con `main=spanish`** y el abstract en inglés envuelto en
  `\begin{otherlanguage}{english}`. Sin eso, `babel` escribe «Resumen» dos
  veces, una por cada abstract.
- **`\addto\captionsspanish{\renewcommand{\tablename}{Tabla}}`** — por defecto
  `babel`-español rotula las tablas como «Cuadro», que no coincide con el
  «Tabla N» de las referencias en el texto.
- **`\shorthandoff{<>}` alrededor del TikZ** — `babel`-español vuelve activos
  los caracteres `<` y `>`, lo que rompe las flechas del diagrama de estados.
- **`siunitx` y el `±`** — `\SI{4.74+-0.74}{}` se renderiza como `4,74(74)`.
  Los desvíos están escritos a mano con `\pm`.
- **La ecuación de la regla de demanda** va dentro de un `split` porque no
  entra en el ancho de una columna.

---

## Bibliografía

`referencias.bib` tiene **24 entradas y las 24 están citadas**. Para
comprobarlo después de cualquier cambio:

```bash
grep -c '^\\bibitem' paper.bbl        # debe dar 24
grep -c 'undefined' paper.log         # debe dar 0
```

Agrupadas por tema: fuentes de datos y normativa (CAMMESA, SIG Energía, INDEC,
IRAM, IEEE C57.91), temperatura y demanda, cargas controladas por termostato y
*cold load pickup*, modelado basado en agentes, y topología y vulnerabilidad de
redes eléctricas.

---

## Qué revisar antes de entregar

```bash
grep -n "PENDIENTE\|BORRADOR\|TODO" paper.tex   # debe dar vacío
grep -c "Overfull" paper.log                     # debe dar 0
pdfinfo paper.pdf | grep Pages                   # 8
```

Ver también: [8 · Validación y calibración](8-Validacion-y-calibracion) ·
[9 · Resultados](9-Resultados)
