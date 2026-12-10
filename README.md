# Clasificador de imágenes

Proyecto individual del tercer parcial: clasificador de imágenes creado en Google Colab con transfer learning y MobileNetV2.

## Objetivo

Entrenar una red neuronal capaz de reconocer tres tipos de objetos usando fotografías propias.

## Clases

Completa los nombres reales de las clases utilizadas:

| Clase | Cantidad de fotos |
|---|---:|
| Tornillo | aproximadamente 30 |
| Taquete | aproximadamente 30 |
| Turbo | aproximadamente 30 |

Las imágenes se tomaron con el celular, incluyendo diferentes ángulos, fondos y condiciones de iluminación.

## Modelo

- Modelo base: MobileNetV2 con pesos de ImageNet
- Entrada: `224 × 224 × 3`
- Clasificador: capa densa con activación `softmax`
- Optimizador: Adam
- Función de pérdida: `sparse_categorical_crossentropy`
- Épocas: 8
- División: 80 % entrenamiento y 20 % validación

El cuaderno utilizado es: **`Clasificador_[tu_nombre].ipynb`**

## Resultados

Completa estos datos con los resultados obtenidos en Colab:

- **Exactitud final de entrenamiento:** pendiente — obtener del último valor de `accuracy` en el resultado de `modelo.fit`
- **Exactitud final de validación:** pendiente — obtener del último valor de `val_accuracy` en el resultado de `modelo.fit`
- **Exactitud de las 5 pruebas nuevas:** 100 % (5 de 5 pruebas correctas)

### Gráfica de exactitud

![Gráfica de exactitud](ruta/de/grafica_exactitud.png)

### Matriz de confusión

![Matriz de confusión](ruta/de/matriz_confusion.png)

Analiza aquí los aciertos y errores:

- La clase que obtuvo mejores resultados fue: completar.
- El modelo se confundió principalmente entre: completar.
- Posibles causas del error: completar cuando se puedan revisar las capturas de la matriz de confusión.

## Pruebas con imágenes nuevas

Las siguientes imágenes no formaron parte del conjunto de entrenamiento ni de validación:

| Prueba | Resultado |
|---|---|
| 1 | Correcta |
| 2 | Correcta |
| 3 | Correcta |
| 4 | Correcta |
| 5 | Correcta |

Si subes las fotos al repositorio, organiza los nombres de forma similar a:

```text
pruebas/
├── prueba_1.jpg
├── prueba_2.jpg
├── prueba_3.jpg
├── prueba_4.jpg
└── prueba_5.jpg
```

## Estructura sugerida del repositorio

```text
.
├── README.md
├── Clasificador_[tu_nombre].ipynb
├── dataset.zip
├── matriz_confusion.png
├── grafica_exactitud.png
└── pruebas/
```

## Cómo ejecutar

1. Abrir el cuaderno `.ipynb` en Google Colab.
2. Activar el entorno de ejecución con GPU opcional.
3. Subir `dataset.zip`.
4. Ejecutar todas las celdas en orden.
5. Analizar la gráfica de exactitud y la matriz de confusión.
6. Ejecutar la celda final con cinco imágenes nuevas.
