# Detección Automática de Patologías Agrícolas mediante Visión Computacional 🍃

> **Estado del Proyecto:** Completado | **Accuracy:** 93.6% | **Modelo:** MobileNetV2 (Fine-Tuned)

## 📖 Resumen Ejecutivo
La agricultura moderna enfrenta el reto constante de identificar plagas y enfermedades de manera temprana. La inspección manual es costosa; lenta y propensa al error humano.

Este proyecto presenta una solución de **Deep Learning** end-to-end capaz de diagnosticar el estado de salud en cultivos de papa; tomate y pimiento. Utilizando técnicas avanzadas de **Transfer Learning**; el modelo logra clasificar imágenes en 15 categorías distintas (incluyendo Tizón temprano/tardío y Mancha bacteriana) con una precisión superior al 93%; ofreciendo una alternativa viable para el diagnóstico automatizado en campo.

---

## 🔬 El Desafío Técnico
El desarrollo del modelo enfrentó tres obstáculos principales comunes en datasets del mundo real:

1.  **Alta Variabilidad Visual:** Las enfermedades como el *Tizón Temprano* y el *Tizón Tardío* presentan síntomas visuales extremadamente similares.
2.  **Desbalance de Clases:** Algunas patologías contaban con miles de muestras; mientras que otras tenían una representación mínima; lo que amenazaba con sesgar el modelo hacia las clases mayoritarias.
3.  **Eficiencia Computacional:** Se requería una arquitectura que equilibrara la precisión con la ligereza para un potencial despliegue en dispositivos de borde.

## ⚙️ Metodología y Solución
Para abordar estos retos; se diseñó una estrategia en tres fases:

### 1. Ingeniería de Datos y Balanceo
Se implementó un pipeline robusto para corregir el desbalance del dataset:
* **Data Augmentation:** Generación de variabilidad sintética (rotaciones; zoom; flips) para enriquecer las clases minoritarias.
* **Class Weights:** Cálculo y aplicación de pesos específicos en la función de pérdida para "penalizar" más severamente los errores en las clases difíciles.

### 2. Arquitectura: Transfer Learning
En lugar de entrenar una red masiva desde cero; se optó por **MobileNetV2** pre-entrenada en ImageNet.
* **¿Por qué MobileNetV2?:** Es una arquitectura ligera y eficiente; ideal para inferencia rápida sin sacrificar demasiada precisión frente a modelos más pesados como ResNet.

### 3. Fine-Tuning Progresivo
La estrategia de entrenamiento siguió un flujo de dos etapas:
1.  **Feature Extraction:** Entrenamiento con el modelo base congelado para adaptar las capas superiores al nuevo dominio agrícola.
2.  **Fine-Tuning:** Descongelamiento de las últimas capas convolucionales para ajustar los pesos a las características finas de las hojas y lesiones específicas.

---

## 📊 Resultados e Impacto
El modelo final superó significativamente al baseline inicial, demostrando solidez en las métricas de evaluación:

| Métrica | Resultado |
| :--- | :--- |
| **Accuracy en Test** | **93.60%** |
| **Pérdida (Loss)** | 0.21 |
| **Rendimiento por Clase** | Alta sensibilidad en la detección de enfermedades críticas |

### Conclusión
La combinación de **Transfer Learning** con una estrategia agresiva de manejo de desbalance permitió crear un modelo robusto y generalizable. El sistema demuestra que es posible obtener diagnósticos de nivel experto utilizando arquitecturas eficientes; abriendo la puerta a futuras implementaciones en aplicaciones móviles para agricultores.
