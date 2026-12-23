# nfl-athleticism-xai
Modelado predictivo y explicabilidad (XAI con SHAP) del NGS Athleticism Score en el NFL Combine (2023–2025). Incluye pipeline reproducible en Python, comparativa de 4 familias de modelos (Extra Trees campeón: RMSE 6.19, R² 0.66) y estándares de gobernanza de datos (ISO/IEC 25012 y 42001).

# Predicción y Explicabilidad (XAI) del Puntaje NGS

[Abrir en Google Colab]([https://colab.research.google.com/drive/1oO8Rc5-VLgsTfQXZkPfBTqxpowD9wMCV?usp=sharing](https://colab.research.google.com/drive/1oO8Rc5-VLgsTfQXZkPfBTqxpowD9wMCV?usp=sharing)) | [Leer Informe Ejecutivo](docs/Informe_Ejecutivo.md)

---

## Resumen

Proyecto reproducible en Python para estimar la calificación atlética del NFL Combine (`ngs_athleticism_score`) sobre 510 prospectos (2023–2025) y auditar sus impulsores mediante valores SHAP.

### Métricas Clave (Prueba, n = 102)
* **Campeón:** Extra Trees Regressor (validación cruzada 5-Fold).
* **Error:** RMSE de `6.192` puntos y MAE de `4.632` puntos (escala 0–100).
* **Ajuste:** `R² = 0.661` con `64.7 %` de acierto dentro de ±5 puntos y `74.5 %` en clasificación de niveles atléticos.

---

## Gobernanza y Calidad de Datos

* **ISO/IEC 25012 & NOM-151:** Auditoría de 510 registros únicos, integridad del objetivo y partición estratificada 80/20 sin fuga de datos.
* **LFPDPPP:** Aislamiento previo de nombres e identificadores personales antes del modelado.
* **ISO/IEC 42001:** Explicabilidad global e individual mediante valores SHAP.

## Hallazgos Clave (SHAP)

1. **Speed Score (`± 2.99 pts`):** Principal impulsor; valida que la potencia ajustada al peso supera a la velocidad aislada.
2. **Grupo Posicional (`± 2.13 pts`):** Calibra la expectativa atlética según el rol físico en el Combine.
3. **Salto Vertical (`± 1.43 pts`):** Tercera variable más determinante en la evaluación física.

## Estructura del Repositorio

* `docs/Informe_Ejecutivo.md` — Reporte gerencial con metodología, comparativa y conclusiones.
* `Modelado_Predictivo_y_Explicabilidad_(XAI)_del_NGS_Athleticism_Score_en_el_NFL_Combine_(2023–2025).ipynb` — Cuaderno ejecutable en Colab o entorno local.
* `requirements.txt` — Dependencias de Python.
* `LICENSE` — Licencia MIT.

---

## Cómo Ejecutar

### Opción A: En Google Colab (En la nube)
1. Haz clic en **Abrir en Google Colab** al inicio de este documento.
2. Guarda `players.csv` y `combine_results.csv` dentro de una carpeta llamada `NFL data` en tu Google Drive.
3. Ejecuta todas las celdas desde **Entorno de ejecución > Ejecutar todas**.

### Opción B: En Computadora Local
1. Clona el repositorio y entra al directorio:
   ```bash
   git clone [https://github.com](https://github.com/edsondaniel99/nfl-athleticism-xai.git)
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
