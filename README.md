# Decision Models: Jev vs Gemini

Una comparación práctica y reproducible de **Gemini 3.5 Flash-Lite**, **Gemini Decision 2** y **Jev 1.16** para clasificar, derivar y priorizar solicitudes de atención al cliente.

**Autor:** Miguel Ángel Cotrina Espinoza — [@miguelcotrinaia](https://github.com/miguelcotrinaia)

![Decision Models: una solicitud, tres decisiones](figures/00_portada_decision_models.png)

## Empieza aquí

- [Notebook en GitHub](decision_models_jev_gemini.ipynb)
- [Abrir el notebook en Google Colab](https://colab.research.google.com/github/miguelcotrinaia/decision-models-jev-gemini/blob/main/decision_models_jev_gemini.ipynb)
- [Dataset de 500 tickets](customer_service_decisions_500.csv)
- [Resultados por ticket](results/decision_models_results.csv) · [Métricas de comparación](results/decision_models_metrics.csv)

El notebook está pensado para aprender y reutilizar cada modelo de manera independiente. Puedes copiar la implementación mínima de uno de ellos, adaptarla a tu negocio y omitir por completo el código de evaluación.

## ¿Qué problema resolvemos?

Dado un mensaje de atención al cliente, tomamos tres decisiones en una sola llamada:

| Tipo | Pregunta de negocio | Salida |
|---|---|---|
| Choice | ¿Qué área debe atender la solicitud? | Una de 5 categorías |
| Noul | ¿Necesita intervención de una persona? | Probabilidad de sí, convertida a verdadero/falso con un umbral de 0,5 |
| Score | ¿Qué prioridad tiene la solicitud? | Puntuación de 1 a 5 en la escala del negocio |

Los dos Decision Models entregan respuestas tipadas y probabilidades o puntuaciones. El LLM de referencia genera un JSON mediante un esquema estructurado. En los tres casos se utilizan los mismos mensajes y criterios de negocio.

## Resultados de referencia

Ejecución del 17 de diciembre de 2026. Los tres modelos procesaron los mismos 500 tickets, con 100 % de respuestas válidas.

| Métrica | Gemini 3.5 Flash-Lite | Gemini Decision 2 | Jev 1.16 |
|---|---:|---:|---:|
| Área correcta | 95,2 % | 96,2 % | **97,0 %** |
| Atención humana correcta | 96,6 % | **100 %** | 98,8 % |
| Urgencia exacta | 80,8 % | **86,2 %** | 85,4 % |
| Tres decisiones correctas | 74,4 % | **83,0 %** | 81,8 % |
| Derivaciones omitidas (de 230) | 17 | **0** | 5 |
| Latencia P50 | 548,7 ms | 143,3 ms | **63,2 ms** |
| Latencia P95 | 649,2 ms | 199,4 ms | **94,0 ms** |
| Costo estimado de 500 tickets (USD) | 0,08849 | 0,02479 | **0,01504** |
| Costo proyectado / millón de tickets (USD) | 176,97 | 49,58 | **30,08** |

![Porcentaje de aciertos de cada modelo](figures/01_exactitud_decisiones.png)

Más gráficos: [latencia](figures/02_latencia.png) · [costo](figures/03_costo_por_millon.png) · [intervención humana](figures/04_revision_humana.png).

Los costos se estiman con tokens reportados y tarifas estándar del 17/12/2026; no corresponden a una factura verificada y excluyen promociones. Las proyecciones mantienen la longitud y el patrón de consumo de esta muestra. La latencia incluye SDK, red y API en una ejecución secuencial. P50 y P95 son percentiles de solicitudes válidas, no garantías de servicio.

## Requisitos y ejecución

1. Abre el notebook en [Google Colab](https://colab.research.google.com/) (vía el enlace inicial o subiendo el archivo .ipynb).
2. En el panel **Archivos**, sube **customer_service_decisions_500.csv**.
3. Genera una clave en [Google AI Studio](https://aistudio.google.com/api-keys) para las pruebas 1 y 2; crea una clave en [TypeSafe](https://console.typesafe.ai/) para la prueba 3. Verifica la cuota y la facturación de cada proyecto.
4. En tu equipo, crea **google_api_key.txt** y **typesafe_api_key.txt**, cada uno con su clave como único contenido, y súbelos a `/content/` en Colab. Para probar solamente un proveedor basta con su archivo de clave.
5. Ejecuta las celdas de preparación, reglas de negocio y el modelo que quieras utilizar. Para reproducir la evaluación completa, ejecuta las tres secciones de benchmark y las dos secciones finales.

El notebook instala las dependencias: `langchain-`google-genai``, `langchain-typesafe==0.1.0`, `google-genai` y `pandas`. Usa configuraciones de proveedor separadas, sin OpenRouter ni una capa de abstracción adicional.

> **Primera prueba:** si deseas reducir el consumo, agrega `.head(5)` a la carga del CSV. La evaluación completa efectúa 1.500 solicitudes (500 por modelo), con tres decisiones en cada una. En la ejecución de referencia, el costo total calculado a tarifa estándar fue de aproximadamente US$0,12831. Si aparece un error de cuota en Google, revisa [Rate Limits](https://aistudio.google.com/rate-limit).

**Seguridad:** no publiques los archivos que contienen las claves, ni incluyas secretos en el notebook o sus salidas. El archivo .gitignore incluye patrones para excluirlos; aun así, comprueba el contenido antes de confirmar cambios en Git.

## Dataset

Contiene 500 mensajes sintéticos en español, 100 por cada área (facturación, soporte técnico, seguridad, ventas y retención). Cada área tiene 40 casos explícitos, 30 indirectos, 20 coloquiales y 10 de múltiples intenciones. Son 50 escenarios base con 10 variantes cada uno; no son 500 escenarios independientemente muestreados.

| Columna | Descripción |
|---|---|
| `id` | Identificador único del ticket. |
| `message` | Solicitud que se envía al modelo. |
| `expected_category` | Área esperada; etiqueta de referencia. |
| `expected_human_review` | Necesidad esperada de atención humana (booleano). |
| `expected_urgency` | Urgencia esperada, entero de 1 a 5. |
| `difficulty` | Forma de expresión del mensaje. |
| `scenario_id` | Escenario base que agrupa variantes relacionadas. |

Las etiquetas `expected_*` solo se usan para evaluar las predicciones, nunca como entrada de inferencia. Los mensajes son sintéticos y no incluyen datos reales de clientes.

## Adapta la plantilla a tu negocio

1. Define tus categorías, reglas de selección y rúbrica de urgencia en la sección 3.
2. Elige un modelo y usa sus dos partes reutilizables: **configuración** y **ejemplo mínimo de una solicitud**. Los ejemplos son bloques de código copiables y no se ejecutan al pulsar «Ejecutar todo».
3. Cambia el mensaje por un texto, documento o solicitud de tu propio caso, según las modalidades que admite el modelo.
4. Si quieres evaluar su desempeño, crea un dataset etiquetado representativo y ejecuta la parte del benchmark. Configura umbrales considerando el costo de omisiones y de revisiones innecesarias.

Los ejemplos usan texto; no se evalúan aquí las capacidades multimodales. La comparación es didáctica, no un benchmark general de todos los modelos disponibles. En producción, valida con datos independientes, monitorea errores y contempla alternativas más simples, incluidas reglas y clasificadores convencionales.

## Estructura del repositorio

~~~text
decision-models-jev-gemini/
├── README.md
├── .gitignore
├── decision_models_jev_gemini.ipynb
├── customer_service_decisions_500.csv
├── articulo_decision_models.md
├── results/
│   ├── decision_models_metrics.csv
│   └── decision_models_results.csv
└── figures/
    ├── 00_portada_decision_models.png
    ├── 01_exactitud_decisiones.png
    ├── 02_latencia.png
    ├── 03_costo_por_millon.png
    └── 04_revision_humana.png
~~~

`results/` conserva las mediciones originales (incluida la nueva ejecución de Flash-Lite tras activar la facturación de Google). Si ejecutas el notebook nuevamente, genera en Colab dos CSV nuevos que puedes comparar con los de referencia. La [copia del artículo](articulo_decision_models.md) se ofrece como material de divulgación complementario.

## Documentación

- [Gemini 3.5 Flash-Lite](https://aistudio.google.com/docs/models/gemini-3.5-flash-lite) · [Gemini Decisions API](https://aistudio.google.com/docs/decisions-api) · [Tarifas Gemini](https://aistudio.google.com/docs/pricing)
- [Jev: modelos y tarifas](https://docs.typesafe.ai/models) · [LangChain TypeSafe](https://pypi.org/project/langchain-typesafe/)

---

**Principio de mínima complejidad:** elige la solución más sencilla que satisfaga los requerimientos del negocio sin comprometer su calidad, seguridad ni robustez.

Si el ejercicio te resulta útil, compártelo o deja una estrella para que otros profesionales encuentren la plantilla.
