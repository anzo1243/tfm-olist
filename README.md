# TFM - Olist E-commerce

Proyecto del TFM con tres partes: el cluster de Spark en Docker, los notebooks de Python y los modelos de RapidMiner.

## Requisitos

- Docker Desktop instalado y abierto
- Python 3.10 o superior
- RapidMiner Studio (solo si quieres abrir los `.rmp`)

## 1. Levantar el cluster de Spark

Desde la carpeta `spark/`:

```bash
cd spark
docker compose up -d
```

Cuando los contenedores estén arriba, abre en el navegador:

- Jupyter Lab → http://127.0.0.1:3011 (token: `sparklab`)
- File Manager → http://127.0.0.1:3055 (usuario: `admin`, contraseña: `bigdataspark`)
- Spark Master UI → http://127.0.0.1:8080

Para apagarlo:

```bash
docker compose down
```

## 2. Ejecutar los notebooks

Los notebooks están en `recomendacion_sentimiento/notebooks/`. Puedes abrirlos de dos formas:

**Opción A — Dentro del Jupyter del cluster Spark** (recomendado para el notebook 01, que usa PySpark):

1. Entra en http://127.0.0.1:3011
2. Sube los notebooks o navega hasta ellos
3. Ejecuta las celdas en orden

**Opción B — Jupyter en local:**

```bash
pip install -r requirements.txt
jupyter lab
```

Ejecuta los notebooks por orden:

1. `01_kmeans_segmentacion.ipynb` — segmentación de clientes con K-Means
2. `02_sentiment_clasico_y_lstm.ipynb` — análisis de sentimiento (clásico + LSTM)
3. `03_cnn_imagenes.ipynb` — clasificación de imágenes con CNN
4. `04_filtrado_colaborativo.ipynb` — sistema de recomendación
5. `05_deteccion_fraude.ipynb` — detección de fraude con Isolation Forest

## 3. Modelos de RapidMiner

En la carpeta `modelo_rapidminer/` hay dos procesos:

- `k-means.rmp` — segmentación
- `modelado_final.rmp` — modelado completo

Ábrelos desde RapidMiner Studio (`File → Open Process`) y pulsa **Run**.

## Datos

El dataset de Olist se descarga desde Kaggle:
https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

Coloca los CSV en la carpeta `recomendacion_sentimiento/data/` antes de ejecutar los notebooks.
