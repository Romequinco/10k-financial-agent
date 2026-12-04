# 10k-financial-agent

Agente de investigación financiera sobre informes 10-K de la SEC. Combina hechos XBRL, retrieval sobre el texto,
enrutado de herramientas y evaluación reproducible para NVDA, MSFT, AAPL, GOOGL, META y AMZN (FY2024 y FY2025).

Práctica de *LLMs aplicados a Finanzas* del máster MIAX. Enunciado: [docs/00_enunciado.md](docs/00_enunciado.md).

## Grupo

- Óscar Romero Quincoces
- Daniel García López
- Fernando Dapena Tauste

## Entrega

La entrega de la práctica está en [`entrega/`](entrega/): la presentación en PDF y las respuestas en JSON a las diez
preguntas ciegas. Son copias idénticas de [`informe/Presentacion_Grupo3_10K.pdf`](informe/Presentacion_Grupo3_10K.pdf)
y de [`resultados/ciegas/`](resultados/ciegas/), más el fichero de preguntas recibido.

| Fichero | Contenido |
| --- | --- |
| [`entrega/Presentacion_Grupo3_10K.pdf`](entrega/Presentacion_Grupo3_10K.pdf) | La presentación / informe de la práctica |
| [`entrega/ciegas/preguntas.jsonl`](entrega/ciegas/preguntas.jsonl) | Las 10 preguntas ciegas recibidas el día 24, con su respuesta esperada |
| [`entrega/ciegas/respuestas.json`](entrega/ciegas/respuestas.json) | **Las respuestas finales del agente** a las 10 preguntas: respuesta, cifra, unidad, fuente, cita y `chunk_id` (los campos de `RespuestaFinanciera`) |
| [`entrega/ciegas/predicciones.jsonl`](entrega/ciegas/predicciones.jsonl) | La ejecución completa, una línea por pregunta: respuesta, herramientas llamadas con sus argumentos, tokens, coste y latencia |
| [`entrega/ciegas/resumen.json`](entrega/ciegas/resumen.json) | Métricas agregadas de las 10 preguntas ciegas (acierto micro/macro, por familia, latencia, tokens, coste) |
| [`entrega/ciegas/puntuaciones.jsonl`](entrega/ciegas/puntuaciones.jsonl) | Una línea por pregunta ciega con la evaluación de cifra, cita y trayectoria |
| [`entrega/ciegas/manifest.json`](entrega/ciegas/manifest.json) | Con qué sistema, modelo y commit se generaron (sistema `final`, `google/gemini-3.8-flash`, temperatura 0) |

Resultado en las ciegas: **8/10 (micro 0,80; macro 0,88)**. Numéricas 1/1, extractivas 3/3,
comparativas 2/4 y huecos 2/2, sin errores de ejecución.

## Estado a 23-sep-2026

Las fases 00–05 están implementadas y verificadas: corpus, cuatro herramientas, agente baseline, golden set,
evaluadores y escalera de retrieval. `guardrails.middleware_final()` (06) está implementado: límite de llamadas,
verificador XBRL determinista, cita por frase numerada, `fuente` derivada de la trayectoria y reparación cuando
falta la respuesta estructurada, todo probado sin red. El sistema `final` (retrieval mejorado + esos guardrails)
ya se monta y se ha medido con una ejecución oficial real; `candidato_07` sigue disponible como referencia sin
guardrails.

| Sistema | Qué ejecuta | Resultados | Estado |
| --- | --- | --- | --- |
| `baseline` | Herramientas y retrieval denso original | `resultados/baseline/` | Medido y preservado (histórico, `ling-3.0-flash-fin:free`) |
| `candidato_07` | Mismo agente con retrieval mejorado | `resultados/candidato_07/` | Provisional, sin guardrails |
| `final` | Retrieval mejorado + guardrails del 06 | `resultados/final_entregado/` | **Sistema entregado**, con `google/gemini-3.8-flash` |

El baseline histórico (`ling-3.0-flash-fin:free`) obtuvo 7/7 numéricas, 0/6 extractivas y 0/7 comparativas
(micro 35 %), con 9,85 s, 23.638 tokens y 3,3 llamadas de media por pregunta. Son métricas del artefacto fechado
el 18-sep y commit `bb24fb4`; el coste USD quedó sin dato del proveedor. Se conserva sin tocar.

Una comparación con otro modelo exige re-medir el baseline con ese modelo. Con `nex-agi/nex-n2.5-pro:free` en
las dos filas y el mismo golden, `resultados/baseline_nexn25pro/` obtuvo 7/20 (micro 35 %) y 3/6 huecos, frente
al sistema `final`. La tabla del enunciado la genera `evaluacion.tabla_r11()`, con coste y latencia como
columnas y el mejor valor marcado.

**El sistema entregado es `final` con `google/gemini-3.8-flash`**, que es el modelo que fija el enunciado en su
stack de clase y el valor por defecto de `config.MODELO_ID`. Su par del R11 es `resultados/baseline_entregado/`
frente a `resultados/final_entregado/`, medidos sobre el código que se publica, y la decisión está justificada en el
[notebook 08](notebooks/08_sistema_final_pago.ipynb). Las tandas con `nex-n2.5-pro:free` son la ronda anterior.

> **Aviso sobre los artefactos de la ronda gratuita.** `final`, `final_r2_t1`, `final_r2_t2` y `candidato_07` se
> midieron **antes** del merge del 23-sep que reescribió el retrieval y el prompt de `search_filings`. No se
> regeneran con el código actual y `validar_manifest()` lo detecta. Se conservan como histórico. La tanda
> equivalente sobre el código actual es `resultados/final_libre_actual/`.

Como el proveedor gratuito varía mucho de una hora a otra y `temperature=0` **no** es determinista con él, el
sistema final se mide varias veces. La ejecución oficial es `resultados/final/`; las réplicas están en
`resultados/final_r2_t*`:

| Ejecución | numérica | extractiva | comparativa | hueco | micro | latencia media | errores | USD/pregunta |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `final` (ronda anterior, código previo) | 7/7 | 4/6 | 1/7 | 6/6 | 60 % | 168,8 s | 6 | 0,00 |
| `final_r2_t1` | 7/7 | 1/6 | 4/7 | 6/6 | 60 % | 43,4 s | 0 | 0,00 |
| `final_r2_t2` | 7/7 | 0/6 | **5/7** | 6/6 | 60 % | 79,0 s | 3 | 0,00 |
| `baseline_nexn25pro` | 7/7 | 0/6 | 0/7 | 3/6 | 35 % | 97,8 s | 7 | 0,00 |

Lectura honesta, que es el resultado más importante de esta ronda:

- Con el mismo modelo, el sistema final **gana en todas las familias** frente al agente de partida: comparativas
  0/7 → hasta 5/7, extractivas 0/6 → hasta 4/6, huecos 3/6 → 6/6 en las tres réplicas.
- **Cada familia supera el aprobado en al menos una réplica, pero nunca las cuatro a la vez**, y el motivo está
  medido: el proveedor gratuito descarta entre 0 y 6 preguntas por tanda al agotarse el plazo de 300 s. Donde no
  las descarta, la familia aprueba. La variabilidad de las comparativas la explican los plazos agotados; la de
  las extractivas, que el modelo elige frases distintas en cada pasada.
- Dos extractivas (g3-009 y g3-010) fallan en casi todas las tandas porque el juez no da por equivalente la frase
  citada con la `respuesta_esperada` del golden, que apunta a otra frase del mismo pasaje.
- El coste sale `0,00` porque el proveedor gratuito no informa de ninguno, no porque el agente sea gratis. La
  regla que lo decide queda escrita en `coste_fuente` de cada `resumen.json`.
- Los `PlazoAgotado` agotados **cuentan como fallo del sistema** y nunca salen del denominador. De ahí salió la
  hipótesis de esta ronda —que el límite no era el razonamiento del agente sino la fiabilidad del proveedor—,
  que se midió después y resultó cierta solo a medias (siguiente apartado).

### Por qué el sistema entregado usa el proveedor de pago

La hipótesis de la ronda anterior era que el techo lo ponía el proveedor. El
[notebook 08](notebooks/08_sistema_final_pago.ipynb) la mide cambiando **una sola variable**, el modelo, con el
mismo código, el mismo golden y el mismo juez. La respuesta tiene dos mitades y solo una confirma la hipótesis.

**Confirmado, con evidencia fuerte: fiabilidad y latencia.**

| Ejecución | numérica | extractiva | comparativa | hueco | micro | lat. mediana | errores | USD/preg |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `final_libre_actual` (gratuito) | 7/7 | 2/6 | 0/7 | — | 0,45 | 263,7 s | **9** | 0,00 |
| `final_pago` (t1) | 7/7 | 4/6 | 4/7 | 6/6 | 0,75 | 21,6 s | **0** | 0,0191 |
| `final_pago_r2` (t2) | 7/7 | 2/6 | 3/7 | 6/6 | 0,60 | 21,5 s | **0** | 0,0185 |
| `baseline_pago` | 7/7 | 0/6 | 0/7 | 6/6 | 0,35 | 14,6 s | 3 | 0,0118 |
| `baseline_pago_r2` | 6/7 | 0/6 | 0/7 | 5/6 | 0,30 | 16,5 s | 5 | 0,0104 |

`final_libre_actual` es la fila de control: el mismo código exacto y el mismo juez, solo cambia el modelo.
Perdió **9 de 20 preguntas** por plazo agotado, con latencia mediana de 263,7 s. Las dos tandas de pago no
perdieron ninguna de 40, con mediana de 21 s. Diez preguntas ciegas pasan de un rango de 10 minutos a hora y
media, a unos 4 minutos. **Esa es la razón por la que se entrega con el de pago.**

Y conviene leer el micro con cuidado: el 0,45 del control no significa que el gratuito razone peor, sino que
nueve preguntas no llegaron a responderse y cuentan como fallo. Cuando el gratuito tiene un buen día
(`final_r2_t1`, 0 errores) saca 0,60, exactamente lo mismo que la réplica de pago. **En acierto son
comparables; en terminar la tanda, no.**

**Refutado: el acierto.** La primera tanda dio 0,75 de micro y la réplica dio 0,60, con el mismo modelo, el mismo
código y `temperature=0`. Tres preguntas (g3-012, g3-013, g3-016) cambian de veredicto sin que ninguna de las dos
tandas perdiera una sola pregunta por plazo. Con n=2 **no se puede afirmar que el de pago acierte más, y no se
afirma**: sin la réplica habríamos presentado un 75 % que no se sostiene.

Lo demás que se aprende, en las dos direcciones:

- **Lo estable es el techo.** Las numéricas salen 7/7 en todas las tandas y con los tres modelos. Y cuatro
  preguntas fallan siempre: g3-009 y g3-010 (el juez no da por equivalente la frase citada con la
  `respuesta_esperada`, que apunta a otra frase del mismo párrafo; se decidió no tocar el golden) y g3-018 y
  g3-020 (exigen razonar el split 10:1 de NVIDIA y una nota al pie sobre caja restringida). **El techo
  alcanzable hoy sin tocar el golden es 16/20**, y ninguna tanda lo ha alcanzado.
- **El baseline es inmune al proveedor:** 0,35 de micro con los tres modelos. Su límite es el sistema, no quien
  lo ejecuta. Eso es lo que da valor a las mejoras.
- **En contra nuestra:** `baseline_pago_huecos` acierta 6/6 **sin ningún guardrail**, frente a los 3/6 del
  baseline gratuito. La subida de huecos que atribuimos a la regla de universo también la logra el modelo por sí
  solo; el guardrail hace falta con el proveedor que usábamos, pero su mérito no es exclusivo.
- **Sin explicación establecida:** el baseline con este modelo produce errores 400 esporádicos (3 y 5 por tanda)
  que el sistema `final` no produce (0 en 40). `sanear_args()` es un candidato plausible, pero no deja rastro en
  el registro de `guard`, así que queda como hipótesis.
- **Un error metodológico que conviene contar.** La primera versión de este análisis comparaba contra
  `resultados/final/`, medido en un commit anterior al cambio de retrieval: tenía tres variables y no una. Se
  rehízo contra `final_libre_actual`, una tanda del gratuito sobre el mismo código exacto. Comprobar el *commit*
  del manifiesto, y no solo su campo `retrieval`, es ahora parte del protocolo.

### La tabla del enunciado (R11), sobre el código que se entrega

Mismo modelo en las dos filas, mismo golden y medidas sobre el commit que se publica:

| Sistema | numérica | extractiva | comparativa | hueco | micro | USD/preg | lat. media | llamadas/preg |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `baseline_entregado` | 7/7 | 0/6 | 0/7 | 6/6 | 0,35 | 0,018 | 18,7 s | 3,30 |
| **`final_entregado`** | 7/7 | **2/6** | **4/7** | 6/6 | **0,65** | 0,018 | 22,2 s | **2,20** |

La genera `evaluacion.tabla_r11(('baseline_entregado','final_entregado'))`. El sistema final gana en las tres
familias donde hay margen, con **menos llamadas por pregunta** y a coste prácticamente igual. Y el
`recall_agente` del entregado es **1,00**: de las 13 preguntas con ancla, lo que el agente recuperó contenía la
frase esperada en las 13 (antes 0,77 y 0,92), gracias a volver a filtrar por `item` cuando la pregunta nombra
la sección.

> **Por qué hay varias tandas del mismo sistema.** Durante el 23-sep el retrieval cambió dos veces, y cada
> cambio deja obsoletas las mediciones de `final` anteriores. `final_entregado` y `baseline_entregado` son las
> que corresponden al código publicado; `final_pago`, `final_pago_r2` y `final_libre_actual` son el par de la
> ablación de proveedor, medidas con el código de ese momento y **válidas entre sí**; `final` y `final_r2_t*`
> son la ronda con proveedor gratuito y código anterior. Antes de una medición definitiva hay que congelar
> `src/`.

La ejecución oficial y completa de retrieval `5976eb180c38` mide 13 preguntas con ancla. Su recall@5 pasa de
2/13 en el denso a 4/13 con filtro y 5/13 con BM25; la reescritura conserva 5/13. El 12/13 obtenido en un
experimento manual de `resultados/experimentos/` es diagnóstico exploratorio, no rendimiento del agente ni cifra
del sistema final.

## Instalación en Windows

```powershell
git clone https://github.com/Romequinco/10k-financial-agent.git
cd 10k-financial-agent
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
Copy-Item .env.example .env
# Rellenar OPENROUTER_API_KEY en .env
.venv\Scripts\python.exe -m pytest -q
```

Se requiere Python 3.12 o superior. Hay que ejecutar siempre el intérprete del `.venv` creado en este checkout;
una instalación editable de otra copia del repositorio puede importar código obsoleto.

## Uso

```python
from agente10k import responder, evaluar

respuesta = responder("¿Cuál fue el revenue de NVIDIA en FY2025?")   # sistema "final" por defecto
tabla = evaluar("golden/golden_propio.jsonl", etiqueta="mi_tanda", sistema="final")
```

`responder()` usa `final` por defecto, con el modelo de `config.MODELO_ID`. Tanto `final` como
`candidato_07` buscan con BM25: el agente prepara palabras clave en inglés y filtros de empresa/ejercicio,
sin `item`. El baseline denso sigue disponible con `sistema="baseline"` para reproducir la referencia.
Tras actualizar el código, reinicia el kernel. Las nuevas evaluaciones requieren otra etiqueta para
evitar reutilizar las predicciones del híbrido anterior.

Ejecución completa desde PowerShell:

```powershell
.venv\Scripts\python.exe -c "from agente10k.evaluacion import evaluar; evaluar('golden/golden_propio.jsonl', etiqueta='mi_tanda', sistema='final')"
.venv\Scripts\python.exe -c "from agente10k.evaluacion import tabla_r11; print(tabla_r11(('baseline_nexn25pro','final')).to_string(index=False))"
```

`responder()` usa el sistema `final` por defecto, que es el que se entrega: así las diez preguntas ciegas se
ejecutan sin tocar código, como pide el enunciado. El modelo por defecto es `nex-agi/nex-n2.5-pro:free`
(`AGENTE10K_MODELO` lo cambia), el mismo con el que están medidos `final` y `baseline_nexn25pro`.

Para medir con otro modelo no hace falta tocar código, solo el entorno. Las dos variables van juntas: si se
cambia `AGENTE10K_MODELO` sin cambiar `AGENTE10K_MODELO_JUEZ`, el juez pasa a ser el modelo nuevo por arrastre
y la comparación deja de ser atribuible al agente. Así se midió el sistema entregado (notebook 08):

```powershell
$env:AGENTE10K_MODELO      = "openrouter:google/gemini-3.8-flash"
$env:AGENTE10K_MODELO_JUEZ = "openrouter:google/gemini-3.8-flash"
.venv\Scripts\python.exe -m agente10k golden/golden_propio.jsonl --etiqueta final_pago --sistema final
```

Las órdenes oficiales no llevan ninguna variable de entorno especial. `AGENTE10K_MODO_ACOTADO=1` existe solo para
el banco de modelos del notebook 02: ejecuta únicamente la primera herramienta, no usa `ToolStrategy` y no
reproduce `candidato_07`, así que **no es válido para resultados oficiales**.

`evaluar()` reutiliza `predicciones.jsonl` si ya existe para la etiqueta y coinciden el hash del golden, el
sistema, el modelo, el límite y el retrieval de su `manifest.json` (el commit y el árbol sucio solo dan un aviso).
Para una ejecución nueva se debe elegir una etiqueta nueva o retirar deliberadamente el artefacto anterior; nunca se
sobrescribe el baseline congelado. Una tanda cortada continúa por id al repetir la orden. Sin `juez`, `evaluar()`
crea uno (`AGENTE10K_MODELO_JUEZ` o el modelo del agente); si no puede, avisa y el resumen queda `parcial`, sin
`micro` ni `macro`.

La CLI acepta `baseline`, `candidato_07` y `final`:

```powershell
.venv\Scripts\python.exe -m agente10k golden/golden_propio.jsonl --etiqueta candidato_07 --sistema candidato_07
```

`--sistema final` (el valor por defecto) ya monta retrieval mejorado + los guardrails del 06 y gasta API real.
Si `middleware_final()` no devolviera una pila válida, terminaría con un error explícito (código 2) antes de
crear ningún artefacto, sin sustituir `final` por el baseline ni por el candidato.

## Notebooks

Cada notebook se puede abrir de forma independiente. Los que llaman a OpenRouter usan `EJECUTAR = False` por defecto.

| Nº | Contenido | Estado |
| --- | --- | --- |
| 00 | Entorno, integridad y exploración de datos | Completado |
| 01 | Cuatro herramientas y búsqueda densa | Completado |
| 02 | Agente baseline, salida estructurada y trazas | Completado |
| 03 | Golden propio (20) y golden de huecos (6) | Completado |
| 04 | Evaluadores y baseline guardado | Completado |
| 05 | Filtro, BM25 + denso, RRF y reescritura | Completado |
| 06 | Límite de llamadas y verificación XBRL | Completado; demo sin red |
| 07 | Candidato, comparación baseline/candidato/final | Completado; `final` con datos oficiales |
| 08 | Sistema entregado y decisión de proveedor | Completado; datos reales |
| 09 | Diez preguntas ciegas del día 24 | Estructura lista; pendiente de recibirlas |

## Estructura

| Carpeta | Contenido |
| --- | --- |
| [`entrega/`](entrega/) | La entrega: presentación en PDF y respuestas a las diez preguntas ciegas |
| [`src/agente10k/`](src/agente10k/) | Paquete: datos, tools, retrieval, agente, guardrails y evaluación |
| [`notebooks/`](notebooks/) | Recorrido 00–09; la lógica reutilizable está en `src/` |
| [`golden/`](golden/) | `golden_propio.jsonl` y `golden_huecos.jsonl` |
| [`resultados/`](resultados/) | Ejecuciones, rankings, cachés y experimentos |
| [`informe/`](informe/) | Fuentes y PDF de la presentación |
| [`tests/`](tests/) | Contratos y pruebas sin red |
| [`data/`](data/) | Corpus e índice FAISS del curso |
| [`docs/`](docs/) | Requisitos, teoría, guías y protocolo de entrega |

La rama `main` contiene todo: el código de la rama `codigo` se fusionó en ella y la entrega, que antes era lo único
que había en `main`, está ahora en `entrega/`. La rama `codigo` se conserva como referencia.

## Convenciones de resultados

El nombre de una carpeta de `resultados/` es `<sistema>[_<variante>][_r2_t<n>][_jp][_huecos]`:

| Parte | Qué significa |
| --- | --- |
| `<sistema>` | `baseline`, `candidato_07` o `final`: qué agente se ejecutó |
| `_<variante>` | Con qué modelo: sin sufijo es el histórico, `_nexn25pro` el gratuito actual, `_pago` el de pago |
| `_r2_t<n>` | Réplica de la misma configuración, para estimar la varianza del proveedor |
| `_jp` | **Re-puntuación**, no una ejecución: las mismas predicciones vistas por otro juez (`repuntuar()`) |
| `_huecos` | El golden de huecos en vez del golden propio. `tabla_r11()` lo busca como `<etiqueta>_huecos` |

- `resultados/baseline/` y `resultados/baseline_huecos/`: evidencia histórica congelada; no se sobrescriben
  (`ejecutar_golden` lo impide para cualquier etiqueta que empiece por `baseline`).
- `resultados/candidato_07/`: ejecución provisional completa, siempre descrita como «sin guardrails».
- `resultados/final_pago/`: la ejecución oficial del sistema entregado. `resultados/final/` y las réplicas
  `final_r2_t*` son de la ronda con proveedor gratuito y se midieron con el retrieval ANTERIOR al merge del
  23-sep: se conservan como histórico, pero no se regeneran con el código actual.
- `resultados/retrieval/<huella>/`: escalera aislada y reproducible de retrieval.
- `resultados/experimentos/`: diagnósticos exploratorios; no se presentan como métrica del sistema.

Una etiqueta `_jp` contiene solo `puntuaciones.jsonl` y `resumen.json` (con el campo `repuntuado_de`), nunca
`predicciones.jsonl`: es una fila de *puntuación*, no de *ejecución*, y no debe mezclarse con las demás en la
tabla principal del R11.

No se versionan `.env`, `.venv/`, claves ni material de `docs/raw/`. Véanse el
[índice de documentación](docs/README.md), la [matriz R01–R15](docs/01_requisitos_y_contratos.md) y el
[protocolo de medición y entrega](docs/13_skill_medicion_informe_presentacion.md).
