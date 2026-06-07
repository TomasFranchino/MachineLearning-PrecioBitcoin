# MachineLearning-PrediccionBitcoin

**Predicción del precio de Bitcoin utilizando técnicas de Machine Learning para identificar oportunidades y patrones de mercado.**

## Contexto del Problema
El mercado de criptomonedas, y en particular **Bitcoin**, es altamente volátil. Este proyecto fue desarrollado principalmente con **fines de aprendizaje** para aplicar técnicas avanzadas de Machine Learning. Debido a la naturaleza altamente impredecible del mercado, entendemos que es prácticamente imposible predecir con un 100% de certeza el precio futuro de Bitcoin, por lo que este modelo no fue creado con el objetivo de obtener provecho económico.*

## Análisis Exploratorio de Datos (EDA)
Durante el análisis inicial de los datos (EDA), descubrimos patrones clave que influyen directamente en las variaciones de precio:
*   **Diferencia entre Apertura y Cierre:** Aunque la variación diaria neta suele ser pequeña, crear una nueva característica (feature) basada en esta diferencia nos permite clasificar claramente si la tendencia del día fue al alza o a la baja.
*   **Rango de Precios (Máximo vs Mínimo):** Existe una variabilidad mucho mayor intradía. Observamos que los días con un rango muy amplio de precios suelen anteceder a caídas en el precio de cierre futuro.
*   **Momentum del Mercado:**
    *   Si el precio de cierre está **cerca del máximo** del día, indica un fuerte **momentum alcista** (los compradores dominan).
    *   Si el precio de cierre está **cerca del mínimo**, señala una fuerte **presión bajista** (los vendedores dominan).
    *   Un cierre intermedio refleja alta indecisión en el mercado.

## Modelos de Prueba
Para encontrar la mejor solución, evaluamos una serie de algoritmos de Machine Learning, desde enfoques tradicionales hasta algoritmos avanzados:
*   **Regresión Lineal:** Utilizado como modelo base (baseline) debido a su simplicidad e interpretabilidad.
*   **K-Nearest Neighbors (KNN) Regressor:** Elegido para intentar capturar similitudes no lineales buscando días históricos con comportamientos numéricos parecidos.
*   **Random Forest y XGBoost:** Modelos basados en ensambles de árboles de decisión muy potentes. Fueron probados para intentar capturar interacciones complejas y fuertemente no lineales entre las variables sin necesidad de mucha preparación de datos.
*   **Redes Neuronales (Neural Networks):** Seleccionadas por su capacidad superior para modelar patrones secuenciales ocultos y adaptarse a la naturaleza altamente ruidosa de los datos financieros.

## Métricas de Evaluación
Para medir el rendimiento real de los modelos y saber cuál se equivoca menos, utilizamos métricas estándar para problemas de regresión continua:

*   **Error Cuadrático Medio (MSE):** Penaliza fuertemente los errores grandes al elevar la diferencia al cuadrado.
    $$MSE = \frac{1}{n} \sum_{i=1}^{n} (Y_i - \hat{Y}_i)^2$$
*   **Raíz del Error Cuadrático Medio (RMSE):** Devuelve el error a la misma unidad de medida que la variable objetivo (Dólares USD), lo que facilita su lectura por parte del negocio.
    $$RMSE = \sqrt{\frac{1}{n} \sum_{i=1}^{n} (Y_i - \hat{Y}_i)^2}$$
*   **Error Absoluto Medio (MAE):** El promedio simple de los errores absolutos. Nos dice, en promedio, por cuántos dólares nos equivocamos.
    $$MAE = \frac{1}{n} \sum_{i=1}^{n} |Y_i - \hat{Y}_i|$$

**Resultados de los modelos (Predicción recursiva a 7 días):**
*   **Red Neuronal:** RMSE = **2631.94 USD** | MAE = **1952.43 USD** 🏆 *(Mejor modelo)*
*   **Regresión Lineal:** RMSE = 3400.99 USD
*   **KNN Regressor:** RMSE = 4604.45 USD
*   **Random Forest:** RMSE = 29989.31 USD
*   **XGBoost:** RMSE = 34928.05 USD

**¿Cuál modelo fue el mejor y por qué?**
La **Red Neuronal** obtuvo el mejor rendimiento con el margen de error más bajo. Las redes neuronales demostraron ser excepcionalmente buenas para encontrar patrones abstractos y no lineales en esta serie de tiempo. Por el contrario, los modelos basados en árboles (Random Forest y XGBoost) tuvieron dificultades significativas; estos modelos suelen tener problemas para "extrapolar" valores de tendencias alcistas/bajistas que están fuera del rango de los datos con los que fueron entrenados, lo cual es muy común en los precios de Bitcoin.

## Conclusiones y Aprendizaje
Este proyecto me permitió confirmar una regla de oro en Ciencia de Datos: la **ingeniería de características (Feature Engineering)** —como calcular el momentum a partir de los precios diarios— aporta tanto o más valor que el propio algoritmo. Aprendí a implementar sistemas de **predicción recursiva** (donde la predicción de hoy se usa para predecir el mañana) y descubrí cómo ciertas arquitecturas superan a otras según la naturaleza del dato. 
El **impacto real** de este proyecto es haber construido un modelo funcional capaz de estimar el precio futuro a corto plazo (7 días) con un margen de error promedio de ~$1950 USD, una herramienta sólida que sirve como base cuantitativa para estrategias de trading automatizado o evaluación de riesgos.

## Instalación y Uso
Sigue estos pasos rápidos para clonar el repositorio y ejecutar mis análisis en tu máquina:

1.  **Clona este repositorio:**
    ```bash
    git clone https://github.com/TomasFranchino/MachineLearning-PrediccionBitcoin.git
    cd MachineLearning-PrediccionBitcoin
    ```
2.  **Crea un entorno virtual (Recomendado):**
    ```bash
    python -m venv env
    # En Windows:
    env\Scripts\activate
    # En macOS/Linux:
    # source env/bin/activate
    ```
3.  **Instala las dependencias necesarias:**
    ```bash
    pip install pandas numpy scikit-learn xgboost tensorflow jupyter
    ```
4.  **Ejecuta el entorno interactivo:**
    ```bash
    jupyter notebook
    ```
5.  **Prueba el código:** Navega hasta la carpeta `experimentos` y abre el archivo `pred_with_neural_network_2.ipynb` para ver el flujo de trabajo del mejor modelo en acción.
