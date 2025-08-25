# 📘 Modelos de Clasificación, Regresión y Series de Tiempo

![Banner](Banner.png)

## 🎯 ¿De qué trata este repositorio?

Imagina que tus datos son un cofre del tesoro lleno de pistas. Aquí aprenderás, paso a paso y con ejemplos, a:

1) 🕵️‍♂️ Clasificar y predecir resultados con modelos de Machine Learning.
   - Descubrir qué variables ayudan más a predecir.
   - Entrenar modelos como Random Forest, XGBoost y SVM.
   - Evaluar qué tan bien aciertan.

2) ⏱️ Pronosticar el futuro con Series de Tiempo (ARIMA).
   - Preparar la línea del tiempo (fechas, frecuencia mensual).
   - Ajustar modelos ARIMA y entender sus componentes.
   - Graficar predicciones con bandas de confianza.

Todo explicado con un lenguaje simple pero formal, para que puedas replicarlo y adaptarlo a tus propios datos.

---

## 🗺️ Tu hoja de ruta: contenido del proyecto

Hemos organizado el aprendizaje en varios cuadernos (Jupyter Notebooks). Cada uno es un paso en tu viaje:

### 📚 Notebooks (.ipynb)

1.  1_Clasificacion_Random_Forest.ipynb
    - Objetivo simple: entrenar un bosque de árboles para clasificar. Es robusto y fácil de usar.
    - Qué verás: selección de variables, división train/test, entrenamiento, predicciones y evaluación básica.

2.  2_Clasificacion_Boosting_XGBoost.ipynb
    - Objetivo simple: usar XGBoost (boosting de árboles) para mejorar el rendimiento en datos tabulares.
    - Qué verás: codificación One-Hot de variables categóricas, entrenamiento, importancia de variables, exactitud y matriz de confusión.

3.  3_Clasificacion_SVM.ipynb
    - Objetivo simple: aprender qué es un SVM (Máquina de Vectores de Soporte) y cómo clasifica separando con una “frontera” óptima.
    - Qué verás: selección de X e y, entrenamiento con SVC y predicción sobre nuevos ejemplos.

4.  4_Series_tiempo_ARIMA.ipynb
    - Objetivo simple: pronosticar una serie temporal con ARIMA (p, d, q).
    - Qué verás: preparación temporal (fechas, índice, frecuencia mensual), ajuste del modelo, predicciones y bandas de confianza.

---

## 💾 Datos de ejemplo (datasets)

- train.csv y test.csv (ej. Titanic: usados en clasificación)
- ingresos.csv (de apoyo para ejercicios)
- tabla_insectos.csv (usado por SVM)
- defects_data.csv (usado por ARIMA)

Nota: asegúrate de tener estos archivos en la misma carpeta que los notebooks o ajusta las rutas en tu entorno.

---

## 📂 Estructura general

```
Modelos de Clasificación y Regresión/
├─ 1_Clasificacion_Random_Forest.ipynb
├─ 2_Clasificacion_Boosting_XGBoost.ipynb
├─ 3_Clasificacion_SVM.ipynb
├─ 4_Series_tiempo_ARIMA.ipynb
├─ train.csv
├─ test.csv
├─ ingresos.csv
├─ tabla_insectos.csv
├─ defects_data.csv
├─ README.md
└─ Banner.png (opcional)
```

---

## 🚀 ¡Empecemos! Guía rápida

1) Requisitos previos
- Python 3.9 o superior
- Jupyter Notebook o JupyterLab
- Librerías:
  - pandas, numpy, matplotlib, seaborn (opcional)
  - scikit-learn, xgboost
  - statsmodels (para ARIMA)

2) Instalación de librerías (pip)

```cmd
pip install pandas numpy matplotlib seaborn scikit-learn xgboost statsmodels jupyter
```

3) Abrir los notebooks

```cmd
jupyter notebook
```

- Se abrirá tu navegador: entra a cada notebook y ejecuta las celdas en orden (de arriba hacia abajo).

---

## 🧠 Conceptos clave explicados fácil

### 🔤 Codificación One-Hot (XGBoost y otros)
Convierte texto (como "Sex") en columnas 0/1 para cada categoría. Así los modelos entienden las variables categóricas sin suponer un “orden” falso.

### 🌲 Random Forest
- Muchos árboles de decisión entrenados en diferentes muestras. Luego “votan”.
- Pros: robusto, funciona bien con poco ajuste. Contras: menos interpretable.

### 🌳⚡ XGBoost (Boosting)
- Construye árboles en secuencia, cada uno corrige errores del anterior.
- Pros: gran rendimiento en tabulares; muy configurable. Contras: requiere ajustar hiperparámetros.

### ✂️📏 SVM (Máquina de Vectores de Soporte)
- Busca la mejor “frontera” que separa clases con máximo margen.
- Pros: potente con pocos datos y muchas variables. Contras: sensible a la escala y puede ser más lento en datasets grandes.

### ⏳ ARIMA (Series de tiempo)
- AR (p): memoria de valores pasados.
- I (d): diferencia para quitar tendencia.
- MA (q): corrige usando errores pasados.
- Se escribe como (p, d, q). Ejemplo: (1, 1, 1).

### 🎡 SARIMA (estacional)
- Extiende ARIMA con estacionalidad (P, D, Q, s). Útil si hay patrones repetidos (mensuales, trimestrales…).

---

## ⚖️ ¿Cuál modelo usar y cuándo?

- Pocos datos y fronteras complejas: SVM.
- Tabulares generales con alto rendimiento: XGBoost.
- Solución robusta y fácil: Random Forest.
- Pronósticos en el tiempo sin estacionalidad clara: ARIMA.
- Pronósticos con estacionalidad fuerte: SARIMA.

Regla práctica: empieza simple, evalúa, ajusta hiperparámetros y compara.

---

## 🧪 Evaluación (ideas generales)

- Clasificación: exactitud, matriz de confusión, curvas ROC/PR (según el caso).
- Series de tiempo: MSE/RMSE, MAE y revisión de residuales (deben parecer “ruido”).

---

## 🧯 Problemas comunes y pistas

- CSVs no encontrados: revisa rutas y nombres de archivo.
- One-Hot: asegúrate de aplicar el mismo procesamiento a train y test.
- XGBoost no instalado: instálalo con pip.
- ARIMA:
  - `order` debe tener 3 números (p, d, q).
  - Para `asfreq('MS')` el índice debe ser único; si hay duplicados, agrega por mes (sum/mean) antes de fijar la frecuencia.
  - `fill_between` en gráficos: alinea índices de fechas y revisa NaN.

---

## 🤝 ¿Quieres contribuir?

1) Haz un Fork del repositorio.
2) Crea una rama: `feature/tu-mejora`.
3) Commit de cambios claros y comentados.
4) Push a tu rama y abre un Pull Request explicando la mejora.

---

## 📜 Licencia

Este proyecto está bajo la Licencia MIT. Puedes usarlo, copiarlo y modificarlo libremente. Consulta `LICENSE` para más detalles.

---

## 🙌 Gracias

¡Gracias por explorar estos notebooks! La meta es que puedas aprender, practicar y adaptar estas técnicas a tus propios datos. ¡A experimentar y seguir aprendiendo! 🎉
