# 1. Análisis preliminar del problema

### a. Tipo de problema
El dataset de **Heart Disease Prediction** corresponde a un **problema de clasificación supervisada**, ya que la variable objetivo (`target`) es binaria:
- `0` → No presenta enfermedad cardíaca.
- `1` → Presenta enfermedad cardíaca.

El objetivo es construir un modelo que, a partir de variables clínicas (edad, colesterol, presión arterial, resultados de pruebas, etc.), sea capaz de predecir si un paciente tiene riesgo de enfermedad cardíaca o no.

---

### b. Variables predictoras
Las características pueden clasificarse en:

- **Numéricas continuas:**
  - `age` (edad)
  - `trestbps` (presión arterial en reposo)
  - `chol` (colesterol sérico)
  - `thalach` (máxima frecuencia cardíaca alcanzada)
  - `oldpeak` (depresión del ST inducida por ejercicio)

- **Numéricas discretas / categóricas codificadas:**
  - `cp` (tipo de dolor en el pecho: 4 categorías)
  - `restecg` (resultados electrocardiográficos: 3 categorías)
  - `slope` (pendiente del segmento ST: 3 categorías)
  - `ca` (número de vasos principales coloreados por fluoroscopia: 0–3)
  - `thal` (talasemia: 3 categorías)

- **Binarias:**
  - `sex` (0 = mujer, 1 = hombre)
  - `fbs` (glucemia en ayunas > 120 mg/dl: 1 = sí, 0 = no)
  - `exang` (angina inducida por ejercicio: 1 = sí, 0 = no)
  - `target` (variable objetivo: 0 = sano, 1 = enfermo)

---

### c. Protocolo de adquisición de los datos
Este dataset proviene de la base de datos de **Enfermedad Cardiaca de Cleveland**, recopilada en estudios clínicos por la Cleveland Clinic Foundation y disponible en repositorios como UCI Machine Learning Repository y Kaggle.

- Los datos fueron recolectados en pacientes sometidos a diferentes **pruebas médicas** (electrocardiograma, prueba de esfuerzo, mediciones de colesterol, presión arterial, etc.).
- La variable objetivo fue definida por **diagnóstico médico** tras estas pruebas.
- El dataset se ha utilizado ampliamente en investigación y educación como benchmark para comparar modelos de clasificación en salud.

En resumen, se trata de un conjunto de datos clínicos **real** donde cada fila representa un paciente con sus respectivos parámetros médicos, y el objetivo es detectar presencia o ausencia de enfermedad cardíaca.
