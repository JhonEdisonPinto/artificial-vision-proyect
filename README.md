# ¿Qué tan reconocible sigue siendo un alimento cuando cambia su textura?

Visión Artificial 2026-2 · Grupo 4 · Universidad Nacional de Colombia, sede Medellín.
Proyecto: *Dataset regional de imágenes alimentarias con texturas modificadas para personas mayores*.

Se entrena un clasificador de alimentos (6 clases) y de textura (4 clases: normal, picado, puré, triturado) y se mide si el alimento se sigue reconociendo cuando la textura cambia. Se comparan una CNN pequeña entrenada desde cero y un ConvNeXt-Tiny preentrenado en ImageNet.

## Qué hay en esta carpeta

| Archivo o carpeta | Para qué sirve |
|---|---|
| `1_Entregable_Texturas_Alimentos.ipynb` | **Cuaderno del entregable**: dataset, metodología, resultados y conclusiones. Se ejecuta completo en pocos minutos (no reentrena). |
| `2_Entrenamiento_y_Experimentos.ipynb` | Todo el código que genera los resultados: separación de datos, entrenamiento con checkpoints, evaluación y diagnósticos. |
| `annotations.csv` | Una fila por foto: alimento, textura, bloque, partición train/val/test y alimentos presentes (platos). |
| `labels_platos.csv` | Alimentos presentes en cada foto de plato compuesto (etiquetado visual del equipo). |
| `splits/` | Listas de fotos de train/val/test de la partición principal. |
| `runs/` | Resultados de cada entrenamiento (`<grupo>_s<partición>`): métricas, historial, matrices de confusión. Los pesos `*.pt` no se versionan. |
| `data_proc/` | Fotos reducidas y copias aumentadas (no se versiona; viene en el zip de entrega). |
| `propuesta_texturas(2).html` | Propuesta original del proyecto. |

## Cómo ejecutarlo

1. Crear un entorno e instalar PyTorch según el hardware (<https://pytorch.org>), y luego `pip install -r requirements.txt`.
2. Abrir `1_Entregable_Texturas_Alimentos.ipynb` **desde esta carpeta** y ejecutar todas las celdas.
3. Para reentrenar, abrir el cuaderno 2 y poner en `True` las banderas de la sección 0. Hace falta GPU y tener `data_raw/` (fotos originales y copias aumentadas).

## Resultado principal (media de 5 particiones)

| | Alimento (test propio) | Texturas no vistas | Fotos de internet |
|---|---|---|---|
| CNN desde cero | 0,85 | 0,29 | 0,25 |
| ConvNeXt preentrenado | 1,00 | 0,09 | 0,35 |

Entrenar solo con textura normal no basta: el alimento deja de reconocerse cuando se pica o tritura, y ninguno de los modelos generaliza todavía a fotos de otro origen. Detalles y limitaciones en el cuaderno 1.
