![ZENIX](img/banner_zenix.png)

# NDVI, NDWI y NDMI con Sentinel-2 en Google Earth Engine (Python)

Cuaderno **gratuito** de Google Colab para calcular índices espectrales con Sentinel-2 en tu área de
estudio, sin instalar nada. Hecho por **ZENIX** y explicado paso a paso en español, pensado para
tesis de ingeniería ambiental, agronomía, forestal y geografía.

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/zenix-sac/gee-python-ndvi-sentinel2/blob/main/ndvi_ndwi_ndmi_sentinel2.ipynb)

## Qué hace

- Arma un compuesto mediano de Sentinel-2 sin nubes (máscara SCL) a 10 m.
- Calcula **NDVI**, **NDWI** y **NDMI** y los muestra en un mapa interactivo.
- Clasifica el NDVI por rangos de vigor y te da las **hectáreas por clase** en una tabla.
- Exporta los GeoTIFF a tu Google Drive para abrirlos en QGIS o ArcGIS.
- Incluye problemas frecuentes y cómo citar los datos en tu tesis.

![Resultado de ejemplo](img/ejemplo_ndvi_clases.png)

*Ejemplo incluido: Bajo Piura, mayo a julio de 2024. Cambia el área y las fechas por las tuyas.*

## Antes de empezar

1. Necesitas una cuenta de Google.
2. Crea un proyecto en [Google Cloud](https://console.cloud.google.com/projectcreate) (gratis).
3. Regístralo para uso no comercial en [Earth Engine](https://code.earthengine.google.com/register).
4. Abre el cuaderno con el botón **Abrir en Colab**, escribe el ID de tu proyecto donde dice
   `# <-- CAMBIA` y ejecuta las celdas en orden con `Shift + Enter`.

## ¿Necesitas más análisis para tu tesis?

Este cuaderno es uno de los 9 del **Pack GEE con Python para tesistas**: series de NDVI con MODIS,
clasificación con Random Forest, cambio de cobertura con MapBiomas Perú, inundaciones con
Sentinel-1, temperatura superficial con Landsat, lluvia y sequía con CHIRPS y morfometría de
cuencas. Todos probados con ejemplos reales del Perú.

👉 **[Ver el pack completo](https://go.hotmart.com/T108867240N)**

## Licencia

Cuaderno bajo [CC BY 4.0](LICENSE): puedes usarlo, adaptarlo y compartirlo citando a ZENIX.
Los datos de Sentinel-2 son de Copernicus/ESA, servidos por Google Earth Engine.
