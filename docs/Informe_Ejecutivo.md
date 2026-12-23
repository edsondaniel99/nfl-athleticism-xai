# Informe Ejecutivo: Predicción y Explicabilidad (XAI) del NGS Athleticism Score

**Autor:** Edson Daniel López López  
**Cohorte:** NFL Combine (Clases 2023–2025, N = 510 prospectos únicos)  
**Estándares:** CRISP-DM · ISO/IEC 25012 · ISO/IEC 42001 · LFPDPPP

---

## 1. Resumen Ejecutivo
Este proyecto construye un pipeline reproducible para estimar el **NGS Athleticism Score** (`ngs_athleticism_score`, escala 0–100; rango **51–99 pts** en la cohorte) a partir de pruebas biomecánicas y antropométricas del NFL Combine, auditar su gobernanza y explicar cada predicción mediante **SHAP**.

Tras evaluar cuatro familias con validación cruzada de 5 folds (`5-Fold CV`) y ajustar hiperparámetros sin tocar el conjunto de prueba, el modelo campeón seleccionado fue **HistGradientBoosting** (**RMSE Val 5.964 ± 0.545**). En la muestra ciega de prueba (n = 102) obtuvo:
* **RMSE:** `6.506` puntos (sensibilidad a *outliers*: `±6.5 pts`)
* **MAE:** `4.991` puntos (error medio por prospecto: `±5.0 pts`)
* **R²:** `0.625` (`62.5%` de varianza explicada) | **R² Ajustado:** `0.555` (16 variables) | **sMAPE:** `7.15%`

---

## 2. Gobernanza, Calidad de Datos y Diseño
* **ISO/IEC 25012 y LFPDPPP:** Cruce por `nfl_id`, verificación de unicidad, no nulidad y rango del *target*, cálculo de `age_at_combine` y aislamiento de identificadores personales antes del modelado.
* **Partición temprana y hallazgos en Train (n = 408):** Split estratificado 80/20 por `combine_position` (`Train = 408`, `Test = 102`) previo a auditar faltantes y correlaciones. `speed_score` lidera la correlación lineal (`r = 0.562`), seguido de `vertical` (`0.364`) y `bench_reps` (`0.285`); se descartan redundancias (`wing_span`, `burst_index`).
* **Tratamiento asimétrico (por qué no se imputa igual en todo):** En modelos clásicos (`Ridge`, `SVR`, `Extra Trees`) se aplica `SimpleImputer(strategy="median")` + `StandardScaler` + `OneHotEncoder` porque requieren entradas numéricas completas y sin escala; en `HistGradientBoosting` se aprovechan categorías nativas y partición de faltantes para preservar señales no lineales.
* **ISO/IEC 42001:** Explicabilidad global e individual con `TreeExplainer` / **SHAP** y exportación del artefacto serializado `ngs_athleticism_pipeline.joblib`.

---

## 3. Torneo Multi-Familia y Auditoría Final
La selección del campeón se realizó exclusivamente por `5-Fold CV` en `Train`; la evaluación final en `Test` (n = 102) se reporta para el pipeline ganador:

| Modelo / Etapa | Familia | RMSE | MAE | R² | Notas de auditoría |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **HistGradientBoosting (Campeón)** | Gradient Boosting | **6.506** | **4.991** | **0.625** | Val 5-Fold: `5.964 ± 0.545` (Test n = 102) |
| SVR (Kernel RBF) | Máquinas de Soporte Vectorial | — | — | — | Referencia CV: `6.098 ± 0.180` |
| Extra Trees | Bagging Aleatorizado | — | — | — | Referencia CV: `6.193 ± 0.379` |
| Ridge (Lineal) | Regresión Lineal | — | — | — | Base CV: `7.153 ± 0.226` |

---

## 4. Explicabilidad (SHAP), Smoke Test y Riesgo Operativo
* **Señal biomecánica:** `speed_score` encabeza el impacto absoluto (`|SHAP|`) en el puntaje atlético, calibrado por contexto posicional y pruebas físicas.
* **Smoke test del artefacto (`.joblib`):** Recarga verificada sobre `X_test.head(3)`: **Wyatt Milum** (`74` vs `66.8`), **T'Vondre Sweat** (`63` vs `69.5`) y **Peter Skoronski** (`84` vs `83.9`).
* **Riesgo por bandas:** La detección de prospectos **Élite (≥ 80)** es conservadora y los residuos muestran banda de `±5 pts`, por lo que el modelo debe operar como apoyo a *scouting* y no como descarte automático.

---

## 5. Conclusiones y Siguiente Fase
* **Operación recomendada:** Integrar `ngs_athleticism_pipeline.joblib` como filtro de preselección junto con revisión de video, contexto posicional y reportes médicos; respaldar el `.joblib` en almacenamiento persistente.
* **Escalabilidad (Fase 2):** Base lista para incorporar telemetría cinemática a 10 Hz y métricas de juego real en temporada regular, vigilando *drift* en pruebas opcionales.
