# Clasificacion-de-Automoviles-Arbol-de-Decision-y-Random-Forest-
Árbol de Decisión y Random Forest  para analizar dataset de automóviles


#  Clasificación de Automóviles – Árbol de Decisión y Random Forest  
### Machine Learning con Python y Scikit-Learn

Este repositorio contiene un análisis completo basado en el **Car Evaluation Data Set**, un dataset clásico de clasificación utilizado para evaluar modelos supervisados con variables categóricas.

---

##  Objetivo

El objetivo del proyecto es **predecir la clase o nivel de aceptación de un automóvil** usando diferentes características relacionadas con costos, seguridad y capacidad:

- buying  
- maint  
- doors  
- persons  
- lug_boot  
- safety  

La variable objetivo (`class`) toma valores como: `unacc`, `acc`, `good`, `vgood`.

---

##  Modelos implementados

El proyecto compara dos enfoques principales:

###  Árboles de decisión

Se entrenan dos modelos:

- **Árbol completo**: utiliza todas las variables del dataset.  
- **Árbol reducido**: utiliza únicamente las dos variables más importantes identificadas por el modelo (`persons` y `safety`).

Esto permite analizar:

- La importancia de las variables
- El trade-off entre simplicidad e interpretabilidad
- El impacto de reducir dimensionalidad

###  Random Forest

Se entrenan otros dos modelos:

- **Random Forest completo**: usa todas las variables.  
- **Random Forest reducido**: usa solo `persons` y `safety`.

Con esto se evalúa:

- La mejora en desempeño frente a árboles individuales
- La robustez del modelo
- El comportamiento de la importancia de variables en un modelo de conjunto (ensemble)

---

## Resultados principales

- El **árbol de decisión completo** ofrece un buen desempeño y muestra que `safety` y `persons` son las características más relevantes.
- El **árbol reducido**, usando solo esas dos variables, mantiene un rendimiento razonable y es altamente interpretable.
- El **Random Forest completo** logra el mejor desempeño global, superando a los árboles individuales.
- El **Random Forest reducido** tiene un rendimiento bueno, pero ligeramente inferior al bosque completo, lo que indica que otras variables también aportan información útil.

El análisis incluye:

- Matrices de confusión estilizadas  
- Reportes de clasificación (precision, recall, f1-score)  
- Gráficos de importancia de variables  
- Comparaciones visuales entre:
  - Árbol completo vs árbol reducido  
  - Random Forest completo vs Random Forest reducido  

---

##  Tecnologías utilizadas

- Python 3  
- Pandas  
- Scikit-Learn  
- Seaborn  
- Matplotlib  
- Category Encoders  

---

## 📁 Contenidos del repositorio
│── car_evaluation.csv
│── decision_tree_random_forest_car_evaluation.ipynb
│── README.md



El notebook principal incluye:

- Exploración y preparación del dataset  
- Codificación ordinal de variables categóricas  
- Entrenamiento de árboles de decisión  
- Entrenamiento de Random Forest  
- Visualizaciones y comparaciones  
- Conclusiones finales  

---

## 🚀 Cómo ejecutar

1. Clona el repositorio.
2. Abre el notebook en Jupyter o Google Colab.
3. Asegúrate de tener instalado:
   - `scikit-learn`
   - `pandas`
   - `seaborn`
   - `matplotlib`
   - `category_encoders`
4. Ajusta la ruta del archivo `car_evaluation.csv` si es necesario.

---

## 📬 Autor

Proyecto desarrollado por **Javier Martínez** como parte de mi formación en Machine Learning, Ciencia de Datos y Finanzas Cuantitativas.

---


¡Puedes dejar una estrella en el repositorio y compartirlo en LinkedIn como parte de tu portafolio de proyectos!  


