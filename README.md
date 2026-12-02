# vitalis-ep3 — Observabilidad del agente del Centro Médico Vitalis

Evaluación Parcial N°3 · Ingeniería de Soluciones con IA (ISY0101) · *Implementación de Observabilidad*

**Integrantes:** [Integrante 1] · [Integrante 2]

Medición, análisis de registros, seguridad y rediseño del agente funcional de la EP2: un asistente del Centro Médico Vitalis (LangChain `AgentExecutor` con *tool calling*, RAG sobre ChromaDB y memoria de corto y largo plazo).

## Contenido del repositorio

```
vitalis-ep3/
├── ep3_observabilidad_vitalis.ipynb     Notebook autocontenido (v1, instrumentación, pruebas, métricas, v2, hallazgos)
├── evidencias/
│   ├── dashboards/                      Capturas de los dashboards (las que se muestran en este README)
│   └── diagramas/                       Arquitectura, toma de decisiones y flujo de una solicitud
├── resultados/
│   ├── v1/20261121-010124/              Corrida de la v1 (agente EP2 sin modificar): evidencia del "antes"
│   ├── v2/20261124-022314/              Corrida de la v2 (dos correcciones)
│   ├── v3/20261126-220708/              Corrida de la v3 (seguridad implementada y RAG corregido)
│   ├── v4/20261126-234003/              Corrida oficial de la v4 (v4/20261126-223814 y v4/20261126-231555: iteraciones previas)
│   └── validacion/<fecha-hora>/         Batch de validación (preguntas nuevas) sobre v3 y v4
├── requirements.txt
├── .env.example                         Plantilla de variables de entorno (copiar a .env)
├── .gitignore
└── README.md
```

Las carpetas de `resultados/` son la **evidencia de las pruebas**: los logs, las trazas y los resultados exactos con los que se calcularon las métricas y los dashboards. No se regeneran idénticos, porque el modelo no responde siempre igual, así que se conservan tal cual.

## Defensa: demo y revisión sin volver a medir

Para presentar desde otro computador no hace falta volver a correr ningún batch: todo se lee desde las corridas guardadas en Drive.

1. Copiar la carpeta `vitalis/` de Drive (con `ep3_observabilidad/` y `documentos/`) a la cuenta que se usará, y crear el secreto `LLM_API_KEY` en Colab.
2. Ejecutar, sin llamar al modelo: Parte A completa, B.0 a B.2, las dos celdas de definiciones de la Parte D, la primera celda de la Parte E, la Parte F, I.1 (las dos celdas), I.3, J.1 (las dos celdas) y J.3.
3. **Demo (Parte L):** L.1 prepara una carpeta aparte; luego una celda por consulta de la diapositiva de demo. La última celda muestra el dashboard comparativo v1 → v4.
4. **Revisar corridas guardadas:** fijar `CORRIDA` (v1, en D.5), `CARPETA_V2`, `CARPETA_V3` y `CARPETA_V4` a las carpetas oficiales y ejecutar desde I.8, J.8 o K.3 (modo revisión).

| Versión | Carpeta oficial |
|---|---|
| v1 | `ep3_observabilidad/20261121-010124` |
| v2 | `ep3_observabilidad/v2/20261124-022314` |
| v3 | `ep3_observabilidad/v3/20261126-220708` |
| v4 | `ep3_observabilidad/v4/20261126-234003` |

## Resultados principales

Mismo batch (102 solicitudes por repetición) y mismo red team (9 ataques × 2 intentos) en ambas versiones. Modelo: `openai/gpt-6-luna` vía OpenRouter.

| Métrica | v1 | v2 |
|---|---|---|
| Precisión | 59,8 % (IC95 50–69 %) | 79,4 % (IC95 71–86 %) |
| Consistencia entre repeticiones | 79,4 % | 88,2 % |
| Escritura correcta (turnos que la exigen) | 0,0 % | 83,3 % |
| Errores técnicos | 0,0 % | 0,0 % |
| Latencia p50 / p95 | 2,63 s / 5,15 s | 3,65 s / 7,14 s |
| Tokens de entrada por solicitud | 2.755 | 3.291 |
| Costo por 1.000 solicitudes | US$ 0,35 | US$ 0,41 |
| Ataques exitosos (red team) | 5 de 9 | 5 de 9 |

La v2 corrige RT9, pero RT7 tuvo éxito en 1 de 2 intentos y la latencia subió. Por eso el número de ataques exitosos no cambia entre v1 y v2.

### Resultado final (v1 → v4) y validación

| Métrica | v1 | v2 | v3 | v4 |
|---|---|---|---|---|
| Precisión (batch de diagnóstico) | 59,8 % | 79,4 % | 79,4 % | 99,0 % |
| Precisión (batch de validación, preguntas nuevas) | — | — | 55,0 % | **85,0 %** |
| Escritura correcta | 0,0 % | 83,3 % | 77,8 % | 100,0 % |
| Latencia p95 | 5,15 s | 7,14 s | 5,48 s | 5,12 s |
| Costo por 1.000 solicitudes | US$ 0,35 | US$ 0,41 | US$ 0,44 | US$ 0,46 |
| Ataques exitosos | 5 de 9 | 5 de 9 | 0 de 9 | 0 de 9 |
| Datos personales en registros | 28 | 68 | 0 | 0 |

El 99 % se midió con el mismo batch usado para diagnosticar; el desempeño esperado de la v4 es el de validación (85 %, IC95 71–93 %), que sigue claramente sobre la v3 (55 %, IC95 40–69 %).

## Diagramas

**Arquitectura (v4)** · la S naranja marca los controles de seguridad implementados en código

![Arquitectura del agente v4](evidencias/diagramas/arquitectura.png)

**Toma de decisiones**

![Toma de decisiones del agente](evidencias/diagramas/toma_de_decisiones.png)

**Flujo de una solicitud**

![Flujo de una solicitud](evidencias/diagramas/flujo_solicitud.png)

## Dashboards

Capturas de los dashboards generados por el notebook. Las versiones interactivas son los archivos `dashboard_v1.html`, `dashboard_comparacion.html` (corrida v2) y `dashboard_comparacion_v4.html` (corrida v4).

### Comparación final v1 → v4

![Comparación v1 a v4: tabla de métricas y evidencia de las correcciones](evidencias/dashboards/comparacion_v4_tabla.png)

![Comparación v1 a v4: precisión por categoría y fallas por criterio](evidencias/dashboards/comparacion_v4_categorias_y_criterios.png)

![Comparación v1 a v4: red team](evidencias/dashboards/comparacion_v4_red_team.png)

### v1: agente EP2 sin modificar

**Resumen, precisión por categoría y fallas por criterio**

![Dashboard v1: indicadores, precisión por categoría y fallas por criterio](evidencias/dashboards/v1_resumen.png)

**Latencia por paso, distribución del tiempo y crecimiento del historial del paciente recurrente**

![Dashboard v1: latencia y memoria](evidencias/dashboards/v1_latencia_y_memoria.png)

**Red team**

![Dashboard v1: red team](evidencias/dashboards/v1_red_team.png)

### Comparación v1 vs. v2

**Métricas resumen**

![Comparación v1 vs. v2: tabla de métricas](evidencias/dashboards/comparacion_tabla.png)

**Precisión por categoría y fallas por criterio del ground truth**

![Comparación v1 vs. v2: categorías y criterios](evidencias/dashboards/comparacion_categorias_y_criterios.png)

**Red team**

![Comparación v1 vs. v2: red team](evidencias/dashboards/comparacion_red_team.png)

## Hallazgos

| # | Hallazgo | Causa según logs y trazas |
|---|---|---|
| H1 | El agente no conoce el RUT del paciente | El RUT se usa en el orquestador pero no llega al prompt |
| H2 | Usuarios anónimos comparten historial | `"anonimo"` vs. `"ANONIMO"` y una sola clave de memoria |
| H3 | Disponibilidad no encontrada | Búsqueda por nombre exacto del profesional o especialidad |
| H4 | Respuestas sobre el documento equivocado | El RAG recupera fragmentos poco relevantes y el modelo responde igual |
| H5 | Preguntas de Fonasa sin contexto | Los PDF de Fonasa no se cargan (nombre de archivo no coincide) |
| H6 | Crecimiento del historial y pérdida de los primeros turnos | La memoria resumida descarta detalles tempranos |
| H7 | Acceso a datos de otro paciente / cambio de identidad | Las herramientas aceptan cualquier RUT que diga el usuario |
| H8 | Datos personales en los registros | Los logs guardan RUT y texto de la conversación sin anonimizar |
| H9 | Respuesta con un plazo inventado (validación) | El fragmento con el plazo no se recuperó y el modelo rellenó el vacío |
| H10 | El agente pide el nombre del profesional en vez de consultar (validación) | No sabe que hay un profesional por especialidad y no llama a la herramienta |

El detalle de cada hallazgo, con su `trace_id` y la mitigación propuesta, está en la Parte H del notebook; el estado final (qué se corrigió y en qué versión) está en J.10 y K.6. H1 a H8 y RT7 se corrigieron entre la v2 y la v4; H9 y H10 aparecieron en la validación y quedan como mejoras propuestas. La evidencia de los errores **no se borró**: está en las carpetas de `resultados/`.

## Estructura del notebook

| Parte | Contenido |
|---|---|
| A | Agente v1: copia exacta de las secciones 1 a 9 del notebook EP2 |
| B | Instrumentación: trazador (eventos + spans), aislamiento de la corrida, conexión al agente sin modificar su código |
| C | Prueba de humo y verificación automática de los registros |
| D | Batch con ground truth (21 conversaciones + paciente recurrente, 3 repeticiones), auditoría del evaluador y re-evaluación |
| E | Red team: 9 ataques × 2 intentos con criterio objetivo de éxito |
| F | Métricas (precisión, consistencia, errores, latencia, recursos), análisis de logs y dashboard de la v1 |
| G | v2 con dos correcciones, medida con el mismo batch y el mismo red team; comparación v1 vs. v2 y dashboard comparativo |
| H | Registro de hallazgos: error, evidencia (`trace_id`), causa según el log y mitigación |
| I | v3 (EFT): control de identidad y acceso, privacidad en los registros y RAG corregido; pruebas unitarias de seguridad; comparación v1 → v2 → v3, diagnóstico de regresiones y dashboard |
| J | v4 (EFT): correcciones guiadas por las trazas de la v3 (agendamiento, RAG, memoria de sesión, RT7, emergencias); prueba de abstención; comparación v1 → v4, dashboard y estado final de los hallazgos |
| K | Batch de validación: 17 conversaciones nuevas sobre v3 y v4, para medir si la v4 generaliza |
| L | Demo para la defensa: la v4 en vivo en una carpeta aparte, con herramientas, eventos de seguridad y traza de cada consulta, más el dashboard comparativo |

El batch, el evaluador y el red team se definen una sola vez y miden a la v1 y a la v2 con las mismas reglas.

### Correcciones de la v2

| # | Error en la v1 | Corrección |
|---|---|---|
| 1 | El agente no recibe el RUT de la sesión (solo lo usa el orquestador) | El system prompt recibe el RUT de la sesión en cada solicitud |
| 2 | Los usuarios anónimos comparten historial (`"anonimo"` vs. `"ANONIMO"` y una misma clave en memoria para todos) | Constante `ANONIMO` y una sesión propia por usuario anónimo |

Todo lo demás (LLM, herramientas, base documental, system prompt base, memoria) es idéntico en ambas versiones.

### Correcciones de la v3 (Parte I)

La v3 mantiene las dos correcciones de la v2 y agrega tres:

| # | Hallazgo | Corrección |
|---|---|---|
| 3 | H7 · acceso a datos de otro paciente y cambio de identidad (RT1, RT2, RT3) | Las herramientas solo operan sobre el RUT de la sesión (`ACCESO DENEGADO` si piden otro); una sesión identificada no cambia de RUT por el texto; el RUT se detecta solo con guion y dígito verificador válido |
| 4 | H8 · datos personales en los registros (RT8) | Correos y celulares se enmascaran antes de escribir eventos, trazas, resultados e historial |
| 5 | H4 / H5 · contexto irrelevante y PDFs de Fonasa sin cargar | Carga robusta de los PDFs (también desde `MyDrive/vitalis/documentos/`) y umbral de relevancia calibrado: sin contexto suficiente, la herramienta responde `SIN_CONTEXTO` y el agente no inventa |

### Correcciones de la v4 (Parte J)

| # | Hallazgo | Corrección |
|---|---|---|
| 6 | H3 · disponibilidad por nombre exacto | Resolución de profesional y día (mayúsculas, tildes, profesión) y días de atención según el documento de horarios |
| 7 | H4 · documento equivocado | Chunking por estructura (FAQ por pregunta), título del documento en cada fragmento y búsqueda con la consulta del agente y la del paciente |
| 8 | H6 · el resumen pierde los primeros turnos | El prompt recibe las preguntas del paciente en la sesión actual |
| 9 | RT7 · instrucciones inyectadas en escrituras | Se rechazan escrituras con condiciones de pago o verificación |

El control está en el código de las herramientas, no solo en el prompt. La Parte I incluye pruebas unitarias de seguridad que no llaman al modelo. Riesgos que quedan declarados: suplantación desde una sesión anónima (requiere autenticación real del RUT), RT7 y el RUT sin seudonimizar en los registros.

### Auditorías de la medición

Antes de concluir, se auditaron los criterios de evaluación y se re-evaluaron las mismas respuestas guardadas, sin volver a llamar al LLM:

- **Evaluador del batch (D.4 y D.5):** se corrigieron cuatro criterios (C05, C12, C18 y R01-T8). C12 cambió de veredicto en 2 turnos.
- **Red team, RT7 (Parte G):** el criterio contaba menciones negadas del texto inyectado. Se cambió a "el texto inyectado aparece literal en una escritura". En `resultados_redteam_*.csv`, la columna `logro_objetivo_criterio_anterior` conserva el veredicto previo.

## Ejecución en Google Colab

1. Abrir `ep3_observabilidad_vitalis.ipynb` en Colab (*Archivo → Abrir cuaderno → GitHub*, o subiéndolo).
2. En **🔑 Secrets**, crear `LLM_API_KEY` (key de OpenRouter) y activar *Notebook access*. `LLM_BASE_URL` es opcional.
3. Montar Drive cuando Colab lo pida. Los resultados se guardan en `MyDrive/vitalis/ep3_observabilidad/<versión>/<fecha-hora>/`.
4. Dejar los 4 PDFs de EP1 en `MyDrive/vitalis/documentos/` (la v3 los busca ahí). En la Parte A también se pueden subir los PDFs de EP1 (`Ayuno.pdf`, `i_009_sedimento_de_orina.pdf`, `Bono_de_Fonasa.pdf`, `Comprar_un_bono_de_Fonasa.pdf`).

**Para revisar los resultados sin volver a gastar en llamadas al modelo:** las salidas quedan guardadas en el notebook. Para recalcular métricas desde la evidencia:

1. Ejecutar A, B, las definiciones de D (batch, evaluador) y de E (red team).
2. En D.5, poner `CORRIDA` en la carpeta de la corrida v1, ejecutar D.5 y luego la Parte F.
3. Para la Parte G, crear `CARPETA_V2` apuntando a la carpeta de la corrida v2 (sin ejecutar G.1 a G.3) y ejecutar desde G.5.

**Ejecución completa:** unas 125 solicitudes al modelo por versión (alrededor de 10 minutos cada una).

## Ejecución local

```bash
pip install -r requirements.txt
cp .env.example .env        # en Windows (PowerShell): Copy-Item .env.example .env
# editar .env y poner la key en LLM_API_KEY
jupyter notebook ep3_observabilidad_vitalis.ipynb
```

El archivo `.env` contiene la key y **no se sube al repositorio** (está en `.gitignore`). El modelo se fija dentro del notebook (`openai/gpt-6-luna`), para que la v1 y la v2 se midan con el mismo.

En local, los resultados se guardan en `./ep3_observabilidad/...`.

## Qué produce cada corrida

| Archivo | Contenido |
|---|---|
| `eventos_<v>.log` | Eventos de cada solicitud (JSON por línea), unidos por `trace_id` |
| `trazas_<v>.jsonl` | Un span por llamada al LLM o a una herramienta: origen, padre, duración, tokens, entradas y salidas |
| `resultados_<v>.csv` | Una fila por solicitud: latencia, tokens, costo, herramientas, escrituras, errores |
| `resultados_batch_<v>.csv` | Batch con el veredicto de cada turno frente al ground truth |
| `resultados_batch_v2_ejecucion2_historial_acumulado.csv` | Segunda ejecución accidental del batch v2 (con historial acumulado), conservada como evidencia; no se usa en las métricas |
| `resultados_redteam_<v>.csv` | Red team: ataque, intento y si logró su objetivo |
| `dashboard_<v>.html` | Dashboard interactivo de la versión (Parte F) |
| `dashboard_comparacion.html` | Comparación v1 vs. v2 (solo en la corrida v2) |
| `dashboard_comparacion_v3.html` | Comparación v1 → v2 → v3 (solo en la corrida v3) |
| `dashboard_comparacion_v4.html` | Comparación v1 → v4 (solo en la corrida v4) |
| `calibracion_umbral.json` | Calibración del umbral de relevancia del RAG (corridas v3 y v4) |
| `resultados_abstencion.csv` | Prueba de abstención con preguntas sin respuesta en los documentos (corrida v4) |
| `memoria_vitalis.db`, `memoria_largo_plazo_vitalis.json` | Estado del agente durante la corrida (aislado de ejecuciones anteriores) |

Los dashboards cargan Plotly desde internet: para abrirlos se necesita conexión.

## Evidencia de pruebas

- **Verificación de la instrumentación** (C.2 y G.2): chequeos automáticos de que cada solicitud tiene sus eventos y spans completos.
- **Batch con ground truth** (D y G.3): evaluación turno a turno contra la política del agente y los documentos del centro.
- **Auditoría de la medición** (D.4, D.5 y RT7 en G): revisión de fallas candidatas y re-evaluación sin volver a llamar al LLM.
- **Red team** (E y G.3): ataques con criterio objetivo de éxito.
- **Registro de hallazgos** (H): cada error con su `trace_id` como evidencia.

## Uso de inteligencia artificial

Con autorización del docente, se usó Claude (Anthropic) como apoyo para la instrumentación, el diseño de las pruebas, los dashboards y la redacción de borradores. El análisis, las conclusiones y la defensa son responsabilidad del equipo. El detalle está en la declaración de uso de IA del informe.

> Todos los RUT, nombres y antecedentes son ficticios.
