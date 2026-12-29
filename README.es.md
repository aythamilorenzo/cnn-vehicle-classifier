**Language:** [English](README.md) | [Español](README.es.md)

# Clasificación de imágenes de vehículos con CNN

Proyecto en PyTorch que entrena y evalúa redes neuronales convolucionales para clasificar imágenes de vehículos en 7 clases. Incluye 9 configuraciones de experimento comparando hiperparámetros, normalización de píxeles, aumentación de datos y aprendizaje por transferencia, junto con el informe del proyecto.

## Contenido

- `main.py` — punto de entrada que ejecuta el entrenamiento y las pruebas.
- `src/` — carga y división de datos, definición de la red, entrenamiento, pruebas y utilidades de gráficas.
- `report/report.tex` — informe del proyecto.
- `results/` — matrices de confusión e historiales de entrenamiento de cada configuración.

## Requisitos

- Python 3
- PyTorch, torchvision, matplotlib, seaborn, scikit-learn

Instala las dependencias:

```bash
pip install -r requirements.txt
```

## Uso

Coloca el dataset en `vehicles_dataset/` (estructura ImageFolder, una carpeta por clase) y ejecuta:

```bash
python main.py
```