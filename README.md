# Estadística Avanzada

Proyectos y Workshops del bloque 2 de Stats for AI sobre regresión múltiple y análisis de series de tiempo.

## Proyectos

- **Evidencia 2 · Regresión múltiple y Q de Tobin.** Analiza los factores asociados con la Q de Tobin aproximada de empresas públicas de Estados Unidos en 2024. Incluye diagnósticos del modelo, métodos robustos y evaluación fuera de muestra. [Notebook](Evidencia_2/e2_b2_yael_charles_A01711111.ipynb) · [Datos](Evidencia_2/)

- **Workshop 3 · Series de tiempo y caminata aleatoria.** Descompone una serie de ventas con STL y aplica simulaciones de Monte Carlo al S&P 500 y al IPC de México. [Notebook](Workshop_3/w3_stats_yael_charles.ipynb)

- **Workshop 4 · Estacionariedad, cointegración y pronóstico.** Explora procesos AR(1), regresión espuria y cointegración. Evalúa modelos ARIMA y SARIMA con el IGAE de México y series de ventas. [Notebook](Workshop_4/w4_stats_yael_charles.ipynb)

## Cómo ejecutar los notebooks

Desde la raíz del repositorio, instala las [dependencias](requirements.txt) e inicia Jupyter.

```powershell
python -m pip install -r requirements.txt
python -m notebook
```

Abre el notebook desde su carpeta para que encuentre los datos locales. Los workshops requieren conexión a internet para descargar datos externos. El Workshop 4 también reutiliza las series de Yahoo Finance guardadas en [`yahoo_data/`](Workshop_4/yahoo_data/).
