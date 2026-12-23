# Informe Ejecutivo: Predicción y Explicabilidad (XAI) del NGS Athleticism Score

**Autor:** Edson Daniel López López  
**Cohorte:** NFL Combine (Clases 2023–2025, n = 510 prospectos)  
**Estándares:** CRISP-DM, ISO/IEC 25012, ISO/IEC 42001, NOM-151 y LFPDPPP

---

## 1. Resumen Ejecutivo
Este proyecto desarrolla un pipeline reproducible para predecir el **NGS Athleticism Score** (escala 0 a 100) a partir de pruebas físicas y antropométricas del NFL Combine, explicando cada predicción mediante valores **SHAP**.

Tras evaluar cuatro familias de algoritmos con validación cruzada (5-Fold), el modelo ganador (**Extra Trees Optimizado**) obtuvo en el conjunto de prueba independiente ($n = 102$):
* **RMSE:** `6.192` puntos (mejorando el base inicial de `6.601`).
* **MAE:** `4.632` puntos | **R²:** `0.661`.
* **Precisión operativa:** `64.7 %` dentro de $\pm 5$ puntos y `74.5 %` de exactitud al clasificar bandas atléticas (*Promedio*, *Sólido*, *Élite*) con `0.0 %` de falsos positivos graves.


---

## 2. Gobernanza y Calidad de Datos

* **ISO/IEC 25012 & NOM-151:** Auditoría de 510 prospectos únicos (`nfl_id`), integridad del objetivo (rango 51–99) y bloqueo de variables posteriores al Combine para evitar *data leakage*.
* **LFPDPPP:** Anonimización y aislamiento previo de nombres e identificadores personales antes del modelado.
* **ISO/IEC 42001:** Explicabilidad algorítmica global e individual mediante descomposición matemática SHAP.

---

## 3. Comparativa del Torneo Multi-Familia (Test, n = 102)

| Modelo Evaluado | Familia | RMSE Test | MAE Test | R² Test |
| :--- | :--- | :---: | :---: | :---: |
| **Extra Trees (Campeón)** | Bagging Aleatorizado | **6.192** | **4.632** | **0.661** |
| HistGradientBoosting | Gradient Boosting | 6.506 | 4.991 | 0.625 |
| SVR (Kernel RBF) | Máquinas de Soporte Vectorial | 6.623 | 5.242 | 0.612 |
| Ridge Regression | Regresión Lineal | 7.471 | 5.726 | 0.506 |

---

## 4. Explicabilidad Biomecánica (Valores SHAP)

1. **Speed Score (`± 2.99 pts`):** Principal impulsor del puntaje; valida que la potencia ajustada al peso supera a la velocidad aislada.
2. **Grupo Posicional (`± 2.13 pts`):** Calibra la expectativa atlética según el rol funcional en el Combine.
3. **Salto Vertical (`± 1.43 pts`) y 40 Yardas (`± 1.36 pts`):** Complementan la medición de explosividad y aceleración lineal.

---

## 5. Conclusiones y Siguiente Fase

* **Impacto en Scouting:** El modelo clasifica con **74.5 % de exactitud** los niveles atléticos y garantiza **0.0 % de falsos positivos extremos** (ningún prospecto *Promedio* fue clasificado como *Élite*).
* **Escalabilidad (Fase 2):** Arquitectura lista para integrar telemetría cinemática a 10 Hz (`combine_tracking.csv`) y métricas de juego real en temporada regular (`player_play.csv`).
