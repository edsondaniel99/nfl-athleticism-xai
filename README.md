# nfl-athleticism-xai
Modelado predictivo y explicabilidad (XAI con SHAP) del NGS Athleticism Score en el NFL Combine (2023–2025). Incluye pipeline reproducible en Python, comparativa de 4 familias de modelos (Extra Trees campeón: RMSE 6.19, R² 0.66) y estándares de gobernanza de datos (ISO/IEC 25012 y 42001).

# nfl-athleticism-xai

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.5+-orange.svg)

Modelado predictivo y explicabilidad (XAI con SHAP) del NGS Athleticism Score en el NFL Combine (2023–2025). Este repositorio contiene un pipeline de Machine Learning reproducible, diseñado bajo estrictos estándares de gobernanza de datos y calidad de software, para predecir el índice atlético de los prospectos del Draft de la NFL.

---

##  Resumen Ejecutivo

El objetivo principal de este proyecto es modelar el **Next Gen Stats (NGS) Athleticism Score** utilizando exclusivamente datos biomecánicos y posicionales obtenidos durante el NFL Combine. A través de un enfoque de **Torneo de Modelos**, se evaluaron cuatro familias de algoritmos (Lineales, Support Vector Machines, Bagging y Boosting).

El modelo campeón, **Extra Trees Regressor**, logró superar la línea base y a sus competidores, alcanzando un **RMSE de 6.19 puntos** y un **R² de 0.66** en un conjunto de prueba completamente independiente ($n=102$). El análisis demuestra que la ingeniería de características —especialmente la creación del *Speed Score*— es fundamental para capturar la señal física sin necesidad de comprometer la integridad del modelo con imputaciones masivas.

---

##  Gobernanza de Datos y Cumplimiento Normativo

El desarrollo de este pipeline sigue los lineamientos internacionales de calidad y ética en Inteligencia Artificial:

1. **Calidad e Integridad (ISO/IEC 25012 & NOM-151):** Se auditaron 510 registros correspondientes a las clases del Draft 2023, 2024 y 2025. Se garantizó la ausencia de duplicados (`nfl_id`) y la integridad estricta del objetivo, eliminando cualquier riesgo de *data leakage* mediante la separación temprana de conjuntos.
2. **Privacidad y Protección de Datos (LFPDPPP):** Los identificadores personales (`nfl_id`, `display_name`) fueron aislados antes del entrenamiento. Los modelos fueron expuestos únicamente a variables biométricas y posicionales.
3. **Transparencia en IA (ISO/IEC 42001):** La naturaleza de "caja negra" de los ensambles de árboles fue resuelta mediante el cálculo de valores **SHAP (SHapley Additive exPlanations)**, permitiendo auditar el peso de cada variable en las predicciones globales e individuales.

---

##  Arquitectura del Pipeline e Ingeniería de Características

El pipeline implementa un diseño modular en `scikit-learn` que separa el preprocesamiento según la naturaleza del algoritmo:

* **Preprocesamiento Clásico (`prep_clasico`):** Utilizado para Ridge, SVR y Extra Trees. Aplica imputación por mediana para variables numéricas, estandarización (`StandardScaler`) y codificación *One-Hot* para variables categóricas.
* **Preprocesamiento Nativo (`prep_nativo`):** Diseñado específicamente para HistGradientBoosting, permitiendo el manejo nativo de valores nulos y tipos de datos categóricos sin transformar la matriz a densa.

### Características Clave Creadas:
$$\text{Speed Score} = \frac{\text{Combine Weight} \times 200}{\text{Forty}^4}$$
*Esta métrica desarrollada por Bill Barnwell demostró la mayor correlación lineal directa con el Target ($r = 0.575$), triplicando la señal de las variables de tiempo y peso por separado.*

---

##  Comparativa de Rendimiento (Torneo de Modelos)

Tras un proceso de optimización de hiperpatámetros mediante `GridSearchCV` (validación cruzada de 5 particiones), los modelos fueron evaluados en el conjunto de prueba ($n=102$):

| Familia de Modelo | Preprocesamiento | RMSE Test | MAE Test | R² Test | Acierto $\pm 5$ pts |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Extra Trees (Campeón)** | Clásico | **6.192** | **4.632** | **0.661** | **64.7%** |
| **HistGradientBoosting** | Nativo | 6.506 | 4.991 | 0.625 | 61.8% |
| **SVR (Kernel RBF)** | Clásico | 6.623 | 5.242 | 0.612 | 58.8% |
| **Ridge (Línea Base)** | Clásico | 7.471 | 5.726 | 0.506 | 51.0% |

> **Nota Operativa:** El modelo Extra Trees no solo minimiza el error cuadrático, sino que clasifica correctamente el 74.5% de los prospectos dentro de bandas operativas de *scouting* (*Promedio*, *Sólido*, *Élite*) con un 0.0% de falsos positivos extremos.

---

##  Explicabilidad del Modelo (XAI con SHAP)

El análisis de importancia global revela que el *NGS Athleticism Score* prioriza fuertemente tres dimensiones:
1. **Speed Score:** Impacto promedio de $\pm 2.99$ puntos NGS.
2. **Combine Position:** Contexto posicional funcional ($\pm 2.13$ puntos NGS).
3. **Salto Vertical:** Explosividad del tren inferior ($\pm 1.43$ puntos NGS).

*Las pruebas opcionales con altos índices de datos faltantes (`bench_reps`, `three_cone`, `short_shuttle` >60% nulos) demostraron tener un peso marginal en la predicción.*

---

##  Instrucciones de Configuración y Ejecución Local

### 1. Clonar el Repositorio
```bash
git clone https://github.com/edsondaniel99/nfl-athleticism-xai.git
cd nfl-athleticism-xai
```

### 2. Crear Entorno Virtual (Python 3.10+)
```bash
python -m venv venv
source venv/bin/activate  # En Windows: venv\Scripts\activate
```

### 3. Instalar Dependencias
```bash
pip install -r requirements.txt
```

### 4. Estructura de Datos Requerida
Asegúrese de colocar los archivos CSV oficiales del NFL Big Data Bowl en la carpeta `data/`:
```text
nfl-athleticism-xai/
│
├── data/
│   ├── players.csv
│   └── combine_results.csv
│
├── src/
│   └── pipeline.py       # Script principal de ejecución
│
├── requirements.txt
└── README.md
```

### 5. Ejecutar el Pipeline
```bash
python src/pipeline.py
```

---

##  Hoja de Ruta: Escalabilidad Futura (Fase 2)

La arquitectura modular del pipeline está lista para integrar la segunda etapa del análisis deportivo:
* **Integración de Telemetría (Sensores a 10 Hz):** Incorporación de métricas cinemáticas provenientes de `combine_tracking.csv`.
* **Modelado de Desaceleración:** Evaluación de la eficiencia en cambios de dirección y velocidad tope en situaciones de juego real (`player_play.csv`).

---

## Licencia

Este proyecto se distribuye bajo la **Licencia MIT**. Siéntase libre de utilizar, modificar y distribuir el código para fines académicos o comerciales, siempre que se incluya el aviso de copyright original.
