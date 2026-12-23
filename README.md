# Predicción y Explicabilidad (XAI) del NGS Athleticism Score en el NFL Combine (2023–2025)

**Autor:** Edson Daniel López López  
**Estándares y marcos:** CRISP-DM · ISO/IEC 25012 · NOM-151 · ISO/IEC 42001 · LFPDPPP

[Abrir en Google Colab](#) | [Leer Informe Ejecutivo](docs/Informe_Ejecutivo.md)

## Resumen Ejecutivo
Este proyecto construye, audita y documenta un pipeline reproducible en Python para estimar el índice oficial **Next Gen Stats Athleticism Score** (`ngs_athleticism_score`, escala 0–100) a partir de mediciones biomecánicas y antropométricas del NFL Combine (cohortes 2023–2025, `N = 510` prospectos únicos). Tras una comparativa entre 4 familias de modelos bajo validación cruzada de 5 folds (`5-Fold CV`) sin fuga de datos, **Extra Trees Regressor** fue seleccionado como modelo campeón y evaluado en una muestra de prueba de `n = 102` prospectos.

El modelo alcanza un **RMSE de 6.192 puntos**, un **MAE de 4.632 puntos** y un **R² de 0.661**, logrando un **64.7 % de acierto dentro de ±5 puntos** y un **74.5 % en la clasificación de niveles atléticos**. El análisis con valores **SHAP** permite auditar los impulsores globales e individuales del puntaje, reforzando su uso como **apoyo de *scouting* y priorización**, no como criterio único de descarte.

## Arquitectura del Pipeline
* **Ingesta y Gobernanza (ISO/IEC 25012, NOM-151 y LFPDPPP):** Cruce de `players.csv` y `combine_results.csv`, auditoría de los 510 registros únicos, validación de integridad del *target* y aislamiento previo de nombres e identificadores personales antes del modelado.
* **Partición Temprana sin Fuga de Datos:** División estratificada 80/20 (`Train = 408`, `Test = 102`) para garantizar una evaluación honesta.
* **Torneo Multi-Familia (5-Fold CV):** Comparativa entre 4 familias de modelos de regresión y selección del campeón (**Extra Trees Regressor**) con base en el desempeño de validación.
* **Evaluación y Explicabilidad (ISO/IEC 42001):** Auditoría de error en escala 0–100, precisión por banda (`±5 pts`), clasificación de niveles atléticos e interpretabilidad global e individual mediante valores **SHAP**.

## Métricas Clave (Prueba, n = 102)
| Métrica | Valor en Test | Lectura operativa para Scouting NFL |
| :--- | :---: | :--- |
| **Modelo Campeón** | Extra Trees Regressor | Validación cruzada `5-Fold CV` |
| **RMSE** | 6.192 | Sensibilidad a *outliers*: `±6.2 pts` |
| **MAE** | 4.632 | Desviación media por prospecto: `±4.6 pts` |
| **R²** | 0.661 | Varianza explicada: `66.1 %` |
| **Acierto en banda `±5 pts`** | 64.7 % | Predicciones cercanas al valor oficial |
| **Clasificación de niveles** | 74.5 % | Consistencia en niveles atléticos |

## Hallazgos Clave (SHAP)
1. **Speed Score (`± 2.99 pts`):** Principal impulsor; valida que la potencia ajustada al peso supera a la velocidad aislada.
2. **Grupo Posicional (`± 2.13 pts`):** Calibra la expectativa atlética según el rol físico en el Combine.
3. **Salto Vertical (`± 1.43 pts`):** Tercera variable más determinante en la evaluación física.

## Estructura del Repositorio
```text
.
├── docs/
│   └── Informe_Ejecutivo.md
├── .gitignore
├── LICENSE
├── Modelado_Predictivo_y_Explicabilidad_(XAI)_del_NGS_Athleticism_Score_en_el_NFL_Combine_(2023–2025).ipynb
├── README.md
└── requirements.txt

```

## Cómo Ejecutar y Reproducir

### Opción A: En Google Colab (En la nube)
1. Haz clic en **Abrir en Google Colab** al inicio de este documento.
2. Guarda `players.csv` y `combine_results.csv` dentro de una carpeta llamada `NFL data` en tu Google Drive.
3. Ejecuta todas las celdas desde *Entorno de ejecución > Ejecutar todas*.

### Opción B: En Computadora Local
1. Clona el repositorio y entra al directorio:
   ```bash
   git clone https://github.com/edsondaniel99/nfl-athleticism-xai.git
   cd nfl-athleticism-xai
   ```
2. Crea un entorno virtual e instala las dependencias:
   ```bash
   python -m venv venv
   source venv/bin/activate  # En Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```
3. Crea una carpeta `data/` en la raíz del proyecto y coloca ahí `players.csv` y `combine_results.csv`.
4. Abre el archivo `.ipynb` en Jupyter Notebook o VS Code y ejecuta todas las celdas.

## Limitaciones y Gobernanza
* **Cobertura de bandas altas:** Los casos fronterizos y las bandas de alto desempeño deben revisarse siempre con video, contexto posicional y reportes médicos.
* **Monitoreo de datos:** Conviene vigilar el comportamiento y posibles sesgos (*drift*) en futuras clases del Draft, especialmente en pruebas opcionales con datos faltantes.
* **Privacidad:** Evita publicar o compartir datos personales no autorizados junto con los resultados del modelo.
