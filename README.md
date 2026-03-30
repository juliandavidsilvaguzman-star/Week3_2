# Week3_2 – Backpropagation y Funciones de Activación

# Descripción del proyecto
Este proyecto implementa desde cero una red neuronal entrenable mediante backpropagation, utilizando únicamente Python, NumPy y Matplotlib, sin librerías de alto nivel como TensorFlow o PyTorch.
El objetivo principal es comparar el comportamiento de dos funciones de activación (Sigmoid y ReLU) en una red neuronal simple, manteniendo constante el dataset, la arquitectura y los hiperparámetros, para analizar su impacto en el proceso de aprendizaje.

# Dataset
Se utiliza un dataset sintético de clasificación binaria en 2D, compuesto por dos nubes gaussianas:

- # Clase 0: centrada en (-1, -1)
- # Clase 1: centrada en (1, 1)
- Total de muestras: 400
- Cada muestra tiene 2 características
- El dataset se baraja aleatoriamente para evitar sesgos durante el entrenamiento

Este tipo de dataset permite visualizar fácilmente tanto los datos como la frontera de decisión aprendida por el modelo.

# Arquitectura de la red neuronal
La red neuronal implementada tiene la siguiente estructura:

- Capa de entrada: 2 neuronas
- Capa oculta: H neuronas (H = 8)
- Capa de salida: 1 neurona

# Características clave:

- La capa oculta utiliza Sigmoid o ReLU (variable de comparación).
- La capa de salida usa Sigmoid, adecuada para estimar probabilidades en clasificación binaria.
- Función de pérdida: Binary Cross-Entropy (BCE).
- Optimización: Descenso de gradiente batch completo.
- Inicialización de pesos tipo Xavier/Glorot para mayor estabilidad.


# Implementación del entrenamiento
El entrenamiento se desarrolla completamente de forma manual, incluyendo:

  # 1. Forward pass
    - Cálculo de activaciones y salidas.
    
  # 2. Cálculo de métricas
    - Loss (BCE)
    - Accuracy

  # 3. Backward pass (Backpropagation)
    - Cálculo de gradientes con respecto a cada parámetro.

  # 4. Actualización de parámetros
    - Actualización de pesos y bias usando tasa de aprendizaje fija.

# Parámetros de entrenamiento:
- Épocas: 400
- Tasa de aprendizaje (LR): 0.1
- Neuronas en capa oculta (H): 8
- Misma semilla y configuración para ambas activaciones


# Comparación de funciones de activación
Se entrenó la red dos veces bajo las mismas condiciones, cambiando únicamente la activación de la capa oculta:

# Sigmoid
- Aprendizaje más gradual y estable.
- Convergencia más lenta.
- Riesgo de gradientes pequeños (saturación).

# ReLU
- Convergencia más rápida en las primeras épocas.
- Loss disminuye más agresivamente.
- Frontera de decisión más definida con menos épocas.

# Se graficó:
- Evolución del loss por época.
- Evolución de la accuracy.
- Frontera de decisión final para cada modelo.


# Resultados observados
- Ambos modelos alcanzan alta accuracy (~0.99).
- ReLU logra un loss final menor que Sigmoid.
- La frontera de decisión generada con ReLU es más clara en menos épocas.
- Sigmoid muestra un comportamiento más suave pero menos eficiente al inicio.


# Conclusiones

- La función de activación tiene un impacto significativo en la velocidad de convergencia del entrenamiento.
- ReLU converge más rápido y reduce el loss de forma más eficiente en este problema.
- Sigmoid es más estable, pero puede verse afectada por saturación y gradientes pequeños.
- Implementar backpropagation manualmente permite comprender a profundidad el flujo de gradientes y el aprendizaje interno de una red neuronal.
- El tamaño de la capa oculta y la tasa de aprendizaje influyen directamente en la rapidez y estabilidad del entrenamiento.
- Para problemas sencillos de clasificación binaria, ambas activaciones funcionan bien, pero ReLU resulta más eficiente computacionalmente.

# Conclusión general:
La comparación evidencia que, aunque Sigmoid y ReLU pueden alcanzar rendimientos similares, ReLU ofrece ventajas claras en velocidad de aprendizaje, lo que explica su uso extendido en redes neuronales modernas.
