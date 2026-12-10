# Clasificador de imágenes

Proyecto individual del tercer parcial realizado por **Gael Contreras Hernández**. El clasificador fue entrenado en Google Colab con MobileNetV2 y fotografías propias de tres objetos.

## Objetivo

Entrenar una red neuronal capaz de reconocer tres tipos de objetos usando fotografías propias.

## Clases

| Clase | Cantidad de fotos |
|---|---:|
| Tornillo | 30 |
| Taquete | 30 |
| Turbo | 30 |

En total se utilizaron **90 imágenes**. Cada clase contiene 10 fotografías con fondo blanco, 10 con fondo negro poroso y 10 con fondo gris reflejante. Las imágenes incluyen variaciones de ángulo y iluminación.

Las carpetas utilizadas fueron `dataset tornillo`, `dataset taquete` y `dataset turbo`.

## Modelo

- Modelo base: MobileNetV2 con pesos de ImageNet
- Entrada: `224 × 224 × 3`
- Clasificador: capa densa con activación `softmax`
- Optimizador: Adam
- Función de pérdida: `sparse_categorical_crossentropy`
- Épocas: 8
- División: 80 % entrenamiento y 20 % validación

El conjunto de datos produjo **72 imágenes de entrenamiento y 18 de validación**.

Cuaderno: [Clasificador_GaelContrerasHernandez.ipynb](Clasificador_GaelContrerasHernandez.ipynb)

## Resultados

- **Exactitud final de entrenamiento:** 98.61 % (`accuracy: 0.9861`)
- **Exactitud final de validación:** 100 % (`val_accuracy: 1.0000`)
- **Exactitud de validación antes de la última época:** alcanzó 100 % en las épocas 6, 7 y 8
- **Exactitud de las pruebas nuevas:** las 15 imágenes adicionales fueron mostradas con una predicción; no se registra una matriz separada de aciertos de estas pruebas

### Gráfica de exactitud

![Gráfica de exactitud](assets/grafica_exactitud.png)

### Matriz de confusión

![Matriz de confusión](assets/matriz_confusion.png)

Analiza aquí los aciertos y errores:

- Las tres clases tuvieron resultados correctos en las 18 imágenes de validación.
- La matriz muestra 10 aciertos de taquete, 2 aciertos de tornillo y 6 aciertos de turbo.
- No se observaron confusiones entre clases en la matriz de validación.
- Las pruebas nuevas se realizaron con fondos azules reflectantes y con luz. El texto del cuaderno indica que estas características pueden influir en las predicciones.
- El cambio de fondo, el reflejo y las condiciones de iluminación son posibles causas de variación en la confianza de las predicciones.

## Pruebas con imágenes nuevas

Se cargaron 15 imágenes nuevas al cuaderno. Los resultados visuales de predicción fueron:

| Prueba | Predicción observada | Confianza |
|---|---|---:|
| 1 | Turbo | 94 % |
| 2 | Tornillo | 95 % |
| 3 | Tornillo | 92 % |
| 4 | Tornillo | 52 % |
| 5 | Tornillo | 68 % |
| 6 | Taquete | 78 % |
| 7 | Taquete | 79 % |
| 8 | Taquete | 52 % |
| 9 | Turbo | 86 % |
| 10 | Turbo | 99 % |
| 11 | Turbo | 99 % |
| 12 | Turbo | 94 % |
| 13 | Tornillo | 97 % |
| 14 | Tornillo | 97 % |
| 15 | Tornillo | 98 % |

Las capturas exportadas del cuaderno se encuentran en [pruebas/](pruebas/).

## Estructura sugerida del repositorio

```text
.
├── README.md
├── Clasificador_GaelContrerasHernandez.ipynb
├── dataset.zip
├── assets/
│   ├── grafica_exactitud.png
│   └── matriz_confusion.png
└── pruebas/
```

## Cómo ejecutar

1. Abrir el cuaderno `.ipynb` en Google Colab.
2. Activar el entorno de ejecución con GPU opcional.
3. Subir `dataset.zip`.
4. Ejecutar todas las celdas en orden.
5. Analizar la gráfica de exactitud y la matriz de confusión.
6. Ejecutar la celda final con cinco imágenes nuevas.
