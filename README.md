# Análisis de Clientes y Segmentación — ConnectaTel

## Objetivo del proyecto
Realizar el análisis exploratorio de datos (EDA), la detección de valores atípicos (*outliers*) mediante *boxplots* y el método IQR, la segmentación de clientes por uso y edad, y la síntesis ejecutiva para **ConnectaTel**. El propósito es identificar problemas de calidad en los datos, caracterizar *heavy users* y respaldar decisiones comerciales de *upselling*, retención y diseño de planes.

## Datasets utilizados
El análisis parte del perfil consolidado de clientes (`user_profile`), construido a partir de los datos de suscripción y consumo de la plataforma (por ejemplo, `megaline_users.csv`, `megaline_calls.csv`, `megaline_messages.csv` y `megaline_plans.csv` en `data/raw/`):

| Campo | Descripción |
|---|---|
| `plan` | Plan contratado por el usuario (p. ej., `Básico`, `Premium`). |
| `age` | Edad del cliente (sujeta a limpieza de valores centinela como `-999` o nulos). |
| `cant_mensajes` | Cantidad total de mensajes enviados. |
| `cant_llamadas` | Cantidad total de llamadas realizadas. |
| `cant_minutos_llamada` | Duración acumulada en llamadas (alinear con `total_minutos_llamada` si aplica). |
| `grupo_uso` | Segmento derivado: `Bajo uso`, `Uso medio`, `Alto uso`. |
| `grupo_edad` | Segmento derivado: `Joven`, `Adulto`, `Adulto Mayor`. |

## Etapas del análisis realizadas
1. **Visualización de *outliers* (BoxPlot):** revisión gráfica de `age`, `cant_mensajes`, `cant_llamadas` y `cant_minutos_llamada` para detectar asimetría y colas superiores.
2. **Cálculo de límites IQR y decisión:** cómputo de `Q1`, `Q3`, `IQR` y límite superior (`Q3 + 1.5 * IQR`) contrastado contra `max` (`.describe()`). Se conservan los *outliers* de uso por corresponder a *heavy users* reales, reportando mediana, `p90` y `p99`.
3. **Segmentación de clientes:** creación de `grupo_uso` y `grupo_edad` con `np.select` y visualización mediante gráficos de barras (`sns.countplot`).
4. **Análisis ejecutivo:** traducción de hallazgos en recomendaciones de planes escalonados, *add-ons* modulares, alertas de consumo y retención.

## Cómo ejecutar el notebook

### Opción 1: Google Colab (recomendada)
1. https://colab.research.google.com/drive/1CJA4h9AM4VKBT7nPMvnguWUD9nqjWh3F?usp=sharing
