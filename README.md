# Prácticas de Visión por Ordenador

Prácticas de la asignatura Visión por Ordenador I (3.º de Ingeniería Matemática, Comillas ICAI, curso 2026-2027). Cada práctica tiene su código en `src/`, los datos que usa y el informe entregado en PDF.

| Práctica | Tema | Contenido |
|---|---|---|
| [Lab_1](Lab_1) | Introducción a OpenCV y espacios de color | Operaciones básicas con imágenes y segmentación por color |
| [Lab_2](Lab_2) | Calibración de cámara | Parámetros intrínsecos y extrínsecos con un damero |
| [Lab_3](Lab_3) | Filtrado y bordes | Filtro gaussiano y detección de bordes con Sobel y Canny |
| [Lab_4](Lab_4) | Extracción de características | Esquinas, rectas con la transformada de Hough y puntos SIFT |
| [Lab_5](Lab_5) | Clasificación y seguimiento | Bolsa de palabras visuales para clasificar imágenes, sustracción de fondo (GMM) y seguimiento de objetos en vídeo |

El proyecto final de la asignatura está en un repositorio aparte: [airspell-computer-vision](https://github.com/Alonso01571/airspell-computer-vision).

## Cómo ejecutarlo

Se necesita Python 3 con Jupyter, OpenCV, NumPy y Matplotlib. El Lab 5 necesita además scikit-learn, pandas y tqdm.

```bash
pip install jupyter opencv-contrib-python numpy matplotlib scikit-learn pandas tqdm
jupyter notebook
```

Abre el cuaderno de la práctica desde su carpeta `src/`, porque las rutas a los datos son relativas.

## Informes

Los informes están escritos en LaTeX a partir de la plantilla de la asignatura (`template/`). Cada carpeta incluye el PDF final como `Informe.pdf`.

## Autores

Alonso Bernabé y Miguel Sobral.
