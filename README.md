# Análisis de Siniestros de Tránsito en Chile (2000–2024)
 
Hace un tiempo estuve estudiando para la Licencia de Conducir Clase B y me di cuenta de que sabía muy poco sobre la realidad vial del país más allá de lo que aparece en campañas de prevención. Eso me motivó a buscar los datos oficiales de CONASET y explorarlos yo mismo.
 
El resultado es este análisis: 25 años de registros de siniestros viales en Chile, desde el año 2000 hasta 2024, con serie histórica desde 1972.
 
---
 
## Qué encontré
 
Algunas cosas que me sorprendieron al mirar los datos:
 
- Chile redujo bastante su tasa de mortalidad vial (de casi 7 fallecidos por cada 100 siniestros en los 70s a menos de 2 hoy), pero el número total de accidentes no bajó
- El peak de accidentes entre las 17:00 y las 20:00 se repite igual en 2000 que en 2024 — es un patrón que no ha cambiado en 25 años
- La Región Metropolitana tiene el mayor volumen de accidentes, pero no es la más peligrosa proporcionalmente — Atacama, Los Ríos y O'Higgins tienen tasas de mortalidad más altas
- La motocicleta pasó de representar el 3% de los fallecidos en 2002 al 15% en 2024, probablemente ligado al crecimiento del delivery urbano
---
 
## Datasets
 
Los datos vienen de [conaset.cl](https://www.conaset.cl/programa/observatorio-datos-estadistica/biblioteca-observatorio/estadisticas-generales/), específicamente de la sección Estadísticas Generales. Son registros oficiales de Carabineros de Chile procesados por CONASET.
 
Los archivos `.xlsx` no están en el repositorio por tamaño, pero puedes descargarlos directamente desde el sitio. En la carpeta `/data` hay instrucciones.
 
El notebook también está publicado en Kaggle con los datos adjuntos:  
  [kaggle.com/code/matiastos/](https://www.kaggle.com/code/matiastos/siniestros-de-tr-nsito-en-chile-2000-2024)
 
---
 
## Stack
 
- Python 3.10+
- Pandas — carga y limpieza de datos
- Matplotlib / Seaborn — visualizaciones
- Jupyter Notebook — entorno de análisis
```bash
pip install pandas openpyxl matplotlib seaborn jupyter
```
 
---
 
## Estructura
 
```
conaset-siniestros-chile/
│
├── analisis_siniestros_CONASET_humanizado.ipynb
│
├── data/
│   └── README.md        # instrucciones para descargar los xlsx
│
└── img/
    ├── grafico1_evolucion_historica.png
    ├── grafico2_tasa_mortalidad.png
    ├── grafico3_regiones_2024.png
    ├── grafico3b_tasa_mortalidad_regional.png
    ├── grafico4_heatmap_horario.png
    └── grafico5_tipo_usuario.png
```
 
---
 
## Cómo ejecutarlo
 
1. Clona el repositorio
2. Descarga los archivos `.xlsx` desde datos.conaset.cl y ponlos en la carpeta `/data`
3. Abre el notebook con Jupyter
4. Ejecuta todas las celdas en orden
Si prefieres no instalar nada, puedes ejecutarlo directamente en Kaggle desde el link de arriba.
 
---
 
*Elaboración propia | Matías Torres Sandoval*
