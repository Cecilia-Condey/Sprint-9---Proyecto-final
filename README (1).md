# 📊 Experimento A/B: Optimización de conversión en Ecommerce

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Proyecto-Completado-success?style=for-the-badge)

## 📌 Descripción del proyecto

¿Qué versión de una landing page genera mejores resultados para un ecommerce?

Este proyecto analiza un experimento A/B de marketing digital para evaluar el desempeño de dos versiones de una página de inicio, utilizando pruebas de hipótesis, análisis exploratorio y visualización de datos para transformar evidencia estadística en decisiones de negocio.

## 🎯 Objetivos

- Comparar el gasto promedio por comprador entre las versiones A y B.
- Determinar si existen diferencias significativas en sus tasas de conversión.
- Evaluar la asociación entre la fuente de tráfico y la conversión.
- Analizar la relación entre el tipo de usuario y la conversión.
- Generar recomendaciones accionables para stakeholders.

## 📁 Dataset

Archivo: `landing_experiment.csv`

| Característica | Descripción |
|---|---|
| Registros | 40,000 usuarios únicos |
| Variables | 9 |
| Periodo | 1 al 28 de enero de 2026 |
| Grupo A (control) | 19,982 usuarios |
| Grupo B (prueba) | 20,018 usuarios |
| Conversiones totales | 5,706 |

Las variables incluyen `user_id`, `date`, `landing`, `region`, `dispositivo`, `traffic_source`, `user_type`, `converted` y `gasto`.

## 🛠️ Tecnologías utilizadas

- **Python:** procesamiento y análisis de datos.
- **Pandas y NumPy:** manipulación y exploración de datos.
- **SciPy:** pruebas t de Welch y chi-cuadrada.
- **Statsmodels:** prueba Z de proporciones.
- **Matplotlib y Seaborn:** visualización de resultados.
- **Jupyter Notebook:** documentación y reproducibilidad.

## 🔬 Metodología

1. Carga, exploración y validación de calidad de datos.
2. Verificación de usuarios únicos, categorías, fechas y consistencia entre gasto y conversión.
3. Formulación de hipótesis y revisión de supuestos estadísticos.
4. Aplicación de pruebas de hipótesis con un nivel de significancia de 0.05.
5. Cuantificación de diferencias absolutas y relativas.
6. Visualización de frecuencias absolutas y proporciones por segmento.
7. Interpretación de resultados y recomendaciones de negocio.

## 📈 Principales resultados

### Comparación de las versiones A y B

| Indicador | Página A | Página B | Incremento relativo |
|---|---:|---:|---:|
| Tasa de conversión | 12.57% | **15.96%** | **+26.92%** |
| Gasto promedio por comprador | 61.09 | **68.75** | **+12.54%** |
| Usuarios convertidos | 2,512 | 3,194 | — |

> La versión B registra aproximadamente 34 conversiones adicionales por cada 1,000 visitantes y un gasto promedio superior en 7.66 unidades monetarias por comprador.

### Resultados de las pruebas estadísticas

| Análisis | Prueba | Valor p | Resultado |
|---|---|---:|---|
| Gasto promedio A vs. B | t de Welch | 3.6276 × 10⁻²¹ | Diferencia significativa |
| Conversión A vs. B | Z de proporciones | 3.7629 × 10⁻²² | Diferencia significativa |
| Fuente de tráfico y conversión | Chi-cuadrada | 0.03414 | Asociación significativa al 5% |
| Tipo de usuario y conversión | Chi-cuadrada | 0.47363 | Evidencia insuficiente de asociación |

### 🌐 Análisis por fuente de tráfico

| Canal | Tasa de conversión | Conversiones |
|---|---:|---:|
| Email | **14.99%** | 918 |
| Ads | 14.74% | 1,759 |
| Referral | 13.88% | 549 |
| Organic | 13.79% | **2,480** |

Email presenta la mayor tasa de conversión observada, mientras que Organic genera el mayor volumen de compras. Las diferencias entre canales son pequeñas y la prueba global no demuestra superioridad significativa entre pares específicos.

### 👥 Análisis por tipo de usuario

Los usuarios nuevos registran una tasa de conversión del 14.36%, frente al 14.09% de los recurrentes. No se encontró evidencia estadística suficiente para justificar una estrategia diferenciada basada únicamente en el tipo de usuario.

## 📊 Visualizaciones

El notebook incluye cuatro visualizaciones:

- Barras agrupadas de conversiones por fuente de tráfico.
- Barras apiladas al 100% por fuente de tráfico.
- Barras agrupadas de conversiones por tipo de usuario.
- Barras apiladas al 100% por tipo de usuario.

Estas gráficas permiten distinguir el volumen de conversiones de la efectividad relativa de cada segmento.

## 💡 Recomendaciones de negocio

- **Implementar la página B** y monitorear su desempeño posterior.
- **Optimizar el tráfico orgánico**, aprovechando su alto volumen de visitantes.
- **Fortalecer las campañas de Email** mediante nuevas pruebas y estrategias de personalización.
- Evaluar costos de adquisición, márgenes y retorno de inversión antes de redistribuir el presupuesto.
- Explorar posibles diferencias en el efecto de la landing page por dispositivo, región, canal y tipo de usuario.

## ⚠️ Limitaciones

- El experimento abarca 28 días; los resultados pueden variar en otros periodos.
- No se dispone de costos de adquisición ni márgenes de rentabilidad.
- Las asociaciones entre variables categóricas no implican causalidad.
- La comparación del gasto se limita a compradores y no demuestra por sí sola un efecto causal sobre el gasto individual.
- No se evaluaron interacciones entre la versión de la página y los segmentos ni se ajustaron las pruebas por comparaciones múltiples. El hallazgo sobre tráfico debe interpretarse como exploratorio.

## 🚀 Cómo reproducir el análisis

Instalar las dependencias:

```bash
pip install pandas numpy scipy statsmodels matplotlib seaborn jupyter
```

Abrir el notebook del proyecto en Jupyter, colocar el dataset en una ubicación accesible y ajustar la ruta original `/datasets/landing_experiment.csv` según el entorno local. Ejecutar las celdas en orden.

## 🧠 Habilidades demostradas

`Data Cleaning` · `Exploratory Data Analysis` · `A/B Testing` · `Hypothesis Testing` · `Statistical Inference` · `Data Visualization` · `Business Analytics` · `Data Storytelling`

## 🏁 Conclusión

La evidencia estadística favorece la versión B de la landing page, que combina una mayor tasa de conversión con un mayor gasto promedio entre sus compradores. El proyecto demuestra cómo integrar análisis estadístico y contexto de negocio para formular recomendaciones fundamentadas en datos.

---

*Proyecto de portafolio de análisis de datos | Python · Estadística aplicada · Marketing Analytics*
