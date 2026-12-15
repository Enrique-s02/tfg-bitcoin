# Análisis multifactorial de los determinantes del precio de Bitcoin

Trabajo de Fin de Grado en Business Analytics. Universidad Francisco de Vitoria.

## Objetivo

Estudiar la relación entre la rentabilidad mensual de Bitcoin, los mercados financieros tradicionales y los indicadores macroeconómicos de Estados Unidos. El periodo analizado comprende enero de 2016 a febrero de 2026 (122 meses).

## Fuentes

- Yahoo Finance: Bitcoin (BTC-USD), S&P 500 (^GSPC) y futuros del oro (GC=F).
- FRED: tipos de interés (FEDFUNDS), IPC (CPIAUCSL) y oferta monetaria (M2SL).
- Fechas históricas de los halvings de Bitcoin.

## Código disponible

- `base_datos_tfg_bitcoin.py`: extracción, integración y transformación de las series mensuales. Genera un Excel con la base y tablas auxiliares. Las fuentes pueden revisar sus datos históricos, por lo que una nueva descarga puede diferir de la base utilizada en la memoria.
- `requirements_tfg_bitcoin.txt`: dependencias de Python para la ingeniería y el análisis del dato.

## Ejecución

```bash
pip install -r requirements_tfg_bitcoin.txt
python base_datos_tfg_bitcoin.py
```

La metodología de análisis de la entrega incluye estadística descriptiva, diagnóstico de series temporales, correlaciones móviles, análisis de eventos, regresión lineal múltiple y Random Forest con validación cronológica. El cuaderno de análisis y el Excel de la entrega deben utilizarse conjuntamente para reproducir los resultados de la memoria.
