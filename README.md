# nfl-athleticism-xai
Modelado predictivo y explicabilidad (XAI con SHAP) del NGS Athleticism Score en el NFL Combine (2023–2025). Incluye pipeline reproducible en Python, comparativa de 4 familias de modelos (Extra Trees campeón: RMSE 6.19, R² 0.66) y estándares de gobernanza de datos (ISO/IEC 25012 y 42001).

# Predicción y Explicabilidad (XAI) del NGS Athleticism Score

[Abrir cuaderno en Google Colab](https://colab.research.google.com/drive/1oO8Rc5-VLgsTfQXZkPfBTqxpowD9wMCV?usp=sharing)
---

## Resumen del Proyecto

Pipeline de aprendizaje automático diseñado en Python y Google Colab para estimar la calificación atlética oficial del NFL Combine (`ngs_athleticism_score`) sobre una cohorte de 510 prospectos (clases 2023–2025) y auditar sus factores clave mediante explicabilidad SHAP.

### Resultados Principales (Conjunto de Prueba, n=102)
* **Modelo ganador:** Extra Trees Regressor (optimizado mediante validación cruzada de 5 particiones).
* **Error de predicción:** RMSE de **6.192 puntos** y MAE de **4.632 puntos** (escala 0–100).
* **Capacidad explicativa:** Coeficiente **R² = 0.661**.
* **Utilidad en reclutamiento:** 64.7 % de acierto dentro de ±5 puntos y 74.5 % de exactitud al clasificar niveles atléticos sin falsos positivos extremos.

---

## Gobernanza y Calidad de Datos

* **Integridad y Cero Fugas (ISO/IEC 25012 & NOM-151):** Validación de registros únicos y separación estratificada 80/20 antes de cualquier transformación.
* **Privacidad (LFPDPPP):** Aislamiento previo de nombres e identificadores personales antes del modelado.
* **Transparencia Algorítmica (ISO/IEC 42001):** Descomposición global e individual de predicciones con valores SHAP.

---

## Hallazgos Clave (SHAP)

1. **Speed Score:** Principal impulsor del puntaje (±2.99 puntos promedio), demostrando que la potencia ajustada al peso pesa más que la velocidad aislada.
2. **Grupo Posicional:** Segundo factor más influyente (±2.13 puntos), calibrando la evaluación según el rol físico en el Combine.
3. **Salto Vertical:** Tercera variable más relevante (±1.43 puntos).

---

## Estructura del Repositorio

* `docs/Informe_Ejecutivo.pdf` — Documento gerencial con metodología, tablas comparativas y conclusiones.
* `Modelado_Predictivo_y_Explicabilidad_(XAI)_del_NGS_Athleticism_Score_en_el_NFL_Combine_(2023–2025).ipynb` — Cuaderno ejecutable con todo el flujo en Python.
* `LICENSE` — Licencia MIT.

---

## Cómo Ejecutar en Google Colab

1. Haz clic en el enlace **Abrir cuaderno en Google Colab** al inicio de este documento.
2. Coloca los archivos `players.csv` y `combine_results.csv` dentro de una carpeta llamada `NFL data` en tu Google Drive.
3. Ejecuta todas las celdas desde el menú **Entorno de ejecución > Ejecutar todas**.
opyright original.
