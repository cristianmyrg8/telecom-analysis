# Análisis de Clientes y Segmentación — ConnectaTel

Proyecto de análisis exploratorio de datos (EDA), detección de valores atípicos (IQR), segmentación de clientes y síntesis ejecutiva para **ConnectaTel**, construido sobre el perfil consolidado de usuarios (`user_profile`).

## Objetivo del proyecto

Evaluar el comportamiento de uso y la composición demográfica de los clientes de ConnectaTel para:
- Identificar problemas de calidad en los datos originales (especialmente en `age` y métricas de consumo).
- Detectar valores extremos (*outliers*) mediante *boxplots* y el método del rango intercuartílico (IQR).
- Segmentar la base por nivel de uso (`grupo_uso`) y franja etaria (`grupo_edad`).
- Entregar recomendaciones comerciales accionables para *upselling*, retención y diseño de planes.

## Estructura del repositorio

```text
├── notebooks/
│   └── eda_segmentacion_connectatel.ipynb   # Flujo completo de limpieza, EDA y segmentación
├── data/
│   ├── raw/                                  # Datasets originales (no modificar)
│   └── processed/                            # Tablas intermedias y user_profile
├── reports/
│   └── figures/                              # Boxplots y gráficos de segmentación exportados
└── README.md
