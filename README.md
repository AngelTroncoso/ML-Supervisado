# Análisis supervisado con Python

Repositorio para organizar los notebooks y materiales prácticos del curso de Google sobre análisis y aprendizaje supervisado. Los notebooks documentan paso a paso el proceso, desde la exploración de los datos hasta la evaluación de los modelos.

## Contenido

La siguiente estructura sirve como guía para incorporar los notebooks:

```text
.
├── README.md
├── notebooks/
│   ├── 01_carga_y_exploracion.ipynb
│   ├── 02_limpieza_y_preparacion.ipynb
│   ├── 03_division_de_datos.ipynb
│   ├── 04_modelo_base.ipynb
│   ├── 05_entrenamiento_de_modelos.ipynb
│   ├── 06_evaluacion_y_comparacion.ipynb
│   └── 07_conclusiones.ipynb
└── data/
    └── README.md
```

> Los directorios y notebooks se irán agregando al repositorio conforme avance el curso. No se incluyen datos en este momento.

## Flujo de trabajo

1. **Carga y exploración:** importar los datos, revisar dimensiones, tipos de variables, valores faltantes y distribución de la variable objetivo.
2. **Limpieza y preparación:** corregir inconsistencias, tratar valores ausentes y codificar variables según sea necesario.
3. **División de datos:** separar entrenamiento y prueba; evitar usar información del conjunto de prueba durante el ajuste.
4. **Modelo base:** establecer una referencia sencilla para comparar resultados.
5. **Entrenamiento:** ajustar los modelos supervisados vistos en el curso y documentar sus parámetros.
6. **Evaluación y comparación:** usar métricas adecuadas al problema de clasificación o regresión y comparar resultados en datos no usados para entrenar.
7. **Conclusiones:** resumir hallazgos, limitaciones y posibles mejoras.

## Cómo ejecutar los notebooks

1. Clona este repositorio y abre la carpeta en JupyterLab, Jupyter Notebook o Google Colab.
2. Instala las dependencias que cada notebook indique. Si se agrega un archivo `requirements.txt`, instálalas con:

   ```bash
   pip install -r requirements.txt
   ```
3. Ejecuta los notebooks en orden, empezando por `01_carga_y_exploracion.ipynb`.
4. Coloca los datos en `data/` únicamente si su licencia y las instrucciones del curso lo permiten. No subas información privada o sensible.

## Convenciones

- Numera los notebooks para indicar el orden recomendado.
- Usa nombres descriptivos y conserva las celdas de explicación junto al código.
- Registra en cada notebook el origen de los datos, las transformaciones y las métricas utilizadas.
- Fija las semillas aleatorias cuando corresponda para facilitar la reproducibilidad.
- No incluyas credenciales, datos sensibles ni archivos de datos que no deban redistribuirse.
