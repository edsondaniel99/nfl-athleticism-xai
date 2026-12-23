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
