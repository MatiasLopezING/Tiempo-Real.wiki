# 7 · Cómo correrlo

## El análisis de datos

```bash
cd TrabajoFinal/analisis
pip install -r requirements.txt     # pandas, numpy, matplotlib
jupyter notebook analisis_demanda.ipynb
```

Correr todas las celdas. Son 59 y tardan **unos 30 segundos**, casi todo en la
celda del BIC, que prueba combinaciones de quiebres sobre 25.625 muestras. No
está colgado.

Al terminar deja en `data/`:

- `demanda_limpio.csv` — la serie sin las 295 muestras descartadas
- `perfil_base_horario.csv`, `curva_temperatura.csv`,
  `participacion_subestaciones.csv` — los insumos del modelo

y en `figuras/` los gráficos de control.

> `demanda_limpio.csv` y `figuras/` están en el `.gitignore` de esa carpeta:
> son salidas, se regeneran.

## El modelo, a mano

1. Abrir **`TrabajoFinal/Archivo Principal/laplata_at.nlogox`** con NetLogo 7.
   El `.nls` y los CSV tienen que estar en la misma carpeta; el modelo lee el
   perfil horario desde `../analisis/data/`.
2. **`setup-ciudad`** — carga la red. En el Command Center aparece el resumen:
   9 nodos AT/AT, 6 AT/MT, 36 barriales MT/BT y ~1.967 hogares.
3. **`usar-dia-real`** — carga las 288 temperaturas del 03/02/2026, el día más
   caluroso del período. O **`usar-90-dias`** para los 25.920 ticks del período
   completo.
4. **`go`** — corre. Un tick son 5 minutos; un día son 288 ticks.

El switch **`modo-agentes?`** alterna entre los hogares que deciden
individualmente y la fórmula agregada, para comparar en vivo.

### Modo manual

`usar-temperatura-manual` vuelve al deslizador, para explorar a mano. Útil para
buscar el umbral exacto en que cada nodo entra en alerta.

## Las corridas en lote (BehaviorSpace)

Los cinco experimentos **están guardados dentro del `.nlogox`**, así que se
corren sin archivo de configuración aparte. Desde la carpeta del modelo:

```bash
/ruta/a/netlogo/NetLogo_Console --headless \
  --model "laplata_at.nlogox" \
  --experiment escenario_90_dias \
  --table salida.csv \
  --threads 8
```

| Experimento | Qué barre | Corridas |
|---|---|---|
| `probe` | nada, 600 ticks, 1 repetición | 1 |
| `escenario_90_dias` | ΔT 0 / +1,5 / +3 | 90 |
| `barrido_agentes` | `modo-agentes?` sí/no | 60 |
| `barrido_umbral` | umbral de sobrecarga 0,90 a 1,10 | 150 |
| `barrido_delta_temp` | ΔT −2 a +6 | 270 |
| `barrido_escala` | `escala` 0,40 a 0,70 | 210 |

**Corré `probe` primero.** Es una repetición de 600 ticks y sirve para
verificar que el modelo compila y que están las seis métricas antes de gastar
horas: con 8 hilos el lote completo son unas 5 a 6 horas.

### Detalles que importan

- **Hace falta el flag `--headless`.** NetLogo 7 abre la interfaz gráfica sin
  él, y entonces ignora el experimento.
- `NetLogo_Console` es un binario, no un script: se ejecuta directo, no con
  `bash`.
- Si falta `basemap_ciudad.png` el modelo lo avisa y sigue sin mapa de fondo.
  En lote conviene que no esté: se importaría una vez por corrida sin que nadie
  lo mire.
- Con agentes el modelo **es estocástico**. Un número suelto no es un
  resultado: cada configuración se corre 30 veces y se reporta media y desvío.

### Las métricas que devuelve

| Métrica | Qué es |
|---|---|
| `max-demanda` | pico de demanda del período, en MW |
| `max-sin-luz` | máximo de clientes sin suministro simultáneos |
| `cortes-acumulados trafos-bt` | cortes de los 36 barriales en todo el período |
| `cortes-acumulados mt-subs` | cortes de las 6 subestaciones AT/MT |
| `map [ t -> [cant-cortes] of t ] sort trafos-bt` | lista de 36: cortes por barrio → **frecuencia de falla por nodo** |
| `cortes-por-dia` | lista de 91: cortes por día → **fechas críticas** |

Las primeras 6 filas del CSV son metadatos de BehaviorSpace: en pandas,
`skiprows=6`.

## Reconstruir el grafo desde los shapefiles

Solo hace falta si se cambian las capas de origen.

```bash
cd TrabajoFinal/test
python build_graph.py        # -> nodes_netlogo.csv, edges_netlogo.csv
python build_barriales.py    # -> barriales_netlogo.csv
python make_basemap.py       # -> basemap_ciudad.png, basemap_completa.png
```

Después copiar los archivos generados a `TrabajoFinal/Archivo Principal/`.

## Regenerar las figuras de validación

```bash
cd TrabajoFinal/entregables-eze
python generar_entregables_eze.py
```

Reproduce las dos figuras y los tres CSV usando los mismos parámetros y
ecuaciones que `reglas_energia.nls`.

## Volver a bajar los datos de CAMMESA

```bash
cd TrabajoFinal/Datasets
python "script La Plata.py"
```

Cachea un JSON por día en `data/laplata_raw/`, así que una segunda corrida no
vuelve a pegarle a la API.

> La columna de temperatura **no la produce ese script**. Ver
> [2 · Datos y limpieza](2-Datos-y-limpieza).

---

## Trabajar en equipo sobre el modelo

El `.nlogox` guarda todo su código dentro de una sola línea de XML. **Git no lo
puede mergear**: si dos personas lo editan a la vez, el merge es un conflicto
de 50 KB en una línea y alguien pierde todo.

Reglas prácticas:

- El `.nlogox` lo toca **una persona por vez**. Avisar antes.
- Todo lo que se pueda escribir en `reglas_energia.nls` va ahí: es texto plano
  y sí mergea.
- Si aparece un conflicto en el `.nlogox`, **no** se resuelve a mano: hay que
  quedarse con una de las dos versiones enteras. Un merge mal resuelto deja
  marcadores `<<<<<<<` adentro del código y NetLogo no abre el archivo.
- Los experimentos de BehaviorSpace viven dentro del `.nlogox`, así que
  agregarlos o cambiarles las repeticiones también cuenta como tocarlo.
