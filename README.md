# Financial Fraud Detection  
**XGBoost + Threshold Policy (FPR-Driven Decisioning)**

Sistema de detección de fraude financiero construido con Python y Machine Learning, enfocado en **maximizar la detección de fraude bajo restricciones operativas reales**, utilizando una **política explícita de False Positive Rate (FPR)**.

---

##  Objetivo del proyecto

Diseñar y evaluar un sistema de detección de fraude en un dataset altamente desbalanceado (**0.17% fraude**), comparando distintos enfoques y finalizando con un modelo **supervisado global (XGBoost)** calibrado mediante una **política de FPR**, como se hace en entornos productivos.

---

##  Enfoques evaluados

1. **Anomaly Detection (Isolation Forest)**  
   - Entrenado solo con transacciones normales  
   - Útil para *screening*, pero genera muchas alertas si se busca alto recall

2. **Sistema de 2 etapas**  
   - *Stage 1*: Screening por anomalía  
   - *Stage 2*: Clasificador supervisado sobre candidatos  
   - Reduce volumen de alertas y mejora precisión, pero el recall queda limitado por el screening

3. **Modelo final (seleccionado)** 
   **XGBoost supervisado global + calibración por FPR**
   - Aprende directamente patrones discriminativos de fraude
   - Permite definir políticas operativas explícitas (ej. “FPR ≤ 2%”)

---

##  Modelo final seleccionado

### XGBoost + Threshold calibrado por política de FPR

- **Dataset:** Credit Card Transactions (Kaggle)
- **Desbalance:** ~0.17% fraude
- **Estrategia:**  
  - Entrenar XGBoost sobre todo el conjunto de entrenamiento  
  - Ajustar el umbral usando solo transacciones normales para cumplir un FPR objetivo

###  Resultados (holdout test)

| Métrica | Valor |
|------|------|
| **Recall (fraude)** | **0.918** |
| **False Positive Rate (FPR)** | **0.020** |
| **Precision** | 0.073 |
| **Alertas generadas** | 1,228 |
| **Fraudes detectados** | 90 / 98 |

**Interpretación operativa:**
> Con una política de FPR del 2%, el sistema captura ~92% del fraude, a costa de ~1,228 alertas.  
Este trade-off es explícito, medible y ajustable según la capacidad operativa del negocio.

---

##  Curva Recall vs FPR (resumen)

| FPR objetivo | Recall | Alertas |
|------|------|------|
| 0.5% | 0.908 | 374 |
| 1% | 0.918 | 659 |
| **2% (final)** | **0.918** | **1,228** |
| 3% | 0.929 | 1,797 |
| 10% | 0.939 | 5,779 |

> El techo de recall está determinado por la información disponible en las variables anonimizadas (PCA).

---

##  Dataset

- **Fuente:** Kaggle – Credit Card Fraud Detection  
- **Features:**
  - `V1`–`V28`: variables anonimizadas (PCA)
  - `Time`, `Amount`
  - `Class`: 0 = normal, 1 = fraude
- **Limitaciones:**
  - No hay historial por cliente, comercio, ubicación o dispositivo
  - Algunas transacciones fraudulentas son estadísticamente similares a las normales

---

##  App interactiva (Gradio)

El proyecto incluye una **aplicación interactiva** construida con **Gradio** para simular un escenario de scoring en producción.

### Funcionalidades:
- Subida de CSV (`Time, V1..V28, Amount`)
- Cálculo de:
  - `fraud_score` (probabilidad de fraude)
  - `alert` según threshold
- **KPI cards**:
  - Total de transacciones
  - Alertas
  - % alertas
  - Recall / Precision / FPR (si el CSV incluye `Class`)
- **Gráfica de distribución del fraud_score**
- Tabla de **Top-N transacciones sospechosas**
- Descarga del CSV con scores y alertas

---

##  Cómo ejecutar

### 1️ Clonar el repositorio
```bash
git clone https://github.com/tu-usuario/financial-fraud-detection.git
cd financial-fraud-detection
