# Análisis multifactorial de los determinantes del precio de Bitcoin

Trabajo de Fin de Grado en Business Analytics, Universidad Francisco de Vitoria. Curso 2026-2027.

## Objetivo

Estudiar la relación entre la rentabilidad mensual de Bitcoin, los mercados financieros tradicionales y los indicadores macroeconómicos de Estados Unidos. El periodo analizado comprende enero de 2016 a febrero de 2026 (122 observaciones mensuales).

## Archivos

- `Análisis Bitcoin.ipynb`: cuaderno revisado de ingeniería y análisis del dato. Incluye la exploración, el diagnóstico de series temporales, las correlaciones móviles, el análisis de eventos, la regresión lineal múltiple y el Random Forest con validación cronológica.
- `Datos mensuales.csv`: exportación de los valores de la hoja Dataset_final del Excel de la entrega. Las cifras se presentan con hasta diez decimales; no sustituye al Excel maestro original.
- `Decisiones de limpieza.csv`: exportación de la hoja Auditoria_y_decisiones del Excel revisado.
- `Extraccion de datos.py`: script auxiliar para descargar las series de Yahoo Finance y FRED y generar una base mensual nueva. No sustituye a la base utilizada en la memoria: los datos históricos pueden haber sido revisados por los proveedores y los precios originales no se han cotejado íntegramente mediante una descarga nueva.
- `requirements.txt`: dependencias de Python.

## Ejecución

Descargar los archivos del repositorio en una misma carpeta e instalar las dependencias:

```bash
pip install -r requirements.txt
jupyter notebook
```

Abrir `Análisis Bitcoin.ipynb` y ejecutar las celdas en orden. El cuaderno utiliza `Base de datos Bitcoin.xlsx` si se encuentra en la carpeta; de lo contrario, utiliza los dos CSV incluidos. Para reproducir los resultados con toda la precisión de origen, usar el Excel maestro de la entrega.

La descarga de datos originales es opcional y no es necesaria para ejecutar el análisis. Si se ejecuta `python "Extraccion de datos.py"`, se generará un archivo separado llamado `Base de datos regenerada.xlsx`.

## Fuentes

- Yahoo Finance: Bitcoin (BTC-USD), S&P 500 (^GSPC) y futuros del oro (GC=F).
- FRED: tipos de interés (FEDFUNDS), IPC (CPIAUCSL) y oferta monetaria (M2SL).
- Fechas históricas de los halvings de Bitcoin.

El dato de IPC de octubre de 2025 se conserva como ausente. El análisis predictivo respeta el orden temporal de las observaciones; los indicadores macroeconómicos pueden estar sujetos a revisiones históricas.
