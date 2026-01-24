# Trabajo Fin de Máster – Clasificación de niveles de deserción y pertinencia en programas de formación titulada del SENA Regional Tolima, mediante aprendizaje automático

Este repositorio contiene el código fuente, notebooks y datasets utilizados en el Trabajo Fin de Máster (TFM), orientado a la **Clasificación de niveles de deserción y pertinencia en programas de formación titulada del SENA Regional Tolima, mediante aprendizaje automático** de los programas de formación del **SENA Regional Tolima**, a partir de información histórica consolidada entre 2011 y 2024.

El proyecto sigue la metodología **CRISP-DM** y aplica técnicas de **aprendizaje automático supervisado** para apoyar la toma de decisiones institucionales.

---


## 📊 Notebooks incluidos

| Notebook | Dataset asociado | Descripción |
|--------|------------------|-------------|
| **EDA Reportes PE-04 del 2011 al 2024.ipynb** | Reporte PE-04 (2011–2024) | Análisis exploratorio, preparación de datos y modelado predictivo del **nivel de deserción** |
| **EDA Panel_Matriz Pertinencia Industria 2011_2024.ipynb** | Matriz de Pertinencia Industrial (2011–2024) | Análisis exploratorio, preparación de datos y modelado predictivo del **nivel de pertinencia** |

Cada notebook es autosuficiente y documenta las decisiones metodológicas adoptadas.

---

## 🔍 Metodología

El desarrollo del proyecto se basa en la metodología **CRISP-DM**, cubriendo las siguientes fases:

1. **Comprensión del negocio**  
   Contexto institucional del SENA y objetivos analíticos.
2. **Comprensión de los datos**  
   Análisis exploratorio (EDA), distribución de variables y desbalance de clases.
3. **Preparación de los datos**  
   Limpieza, imputación, codificación y escalamiento.
4. **Modelado**  
   - Modelos baseline  
   - Árbol de Decisión  
   - Random Forest  
   - Red Neuronal Multicapa (MLP)
5. **Evaluación**  
   Métricas de clasificación, matrices de confusión, análisis train vs test y curvas ROC/AUC multiclase.
6. **Despliegue y visualización**  
   Panel de visual analytics desarrollado en Power BI.

---

## 📈 Métricas de evaluación

Para los modelos de clasificación se emplean:

- Accuracy
- Precision (macro)
- Recall (macro)
- F1-score (macro)
- Matrices de confusión
- Curvas ROC/AUC multiclase (One-vs-Rest)

El uso de métricas macro permite una evaluación más equilibrada en escenarios con **desbalance de clases**, característico de los datasets analizados.

---

## ⚙️ Requisitos de ejecución

### Entorno
- **Python 3.10**

### Librerías principales
- numpy 1.24.x  
- pandas 2.0.x  
- matplotlib 3.7.x  
- seaborn 0.12.x  
- scikit-learn 1.3.x  
- imbalanced-learn 0.11.x  

### Recursos
- No se requiere GPU
- Ejecución en CPU estándar
- Compatible con Jupyter Notebook, JupyterLab y Google Colab

---

## ▶️ Orden recomendado de ejecución

Para reproducir el análisis completo:

1. Ejecutar en orden secuencial `EDA Reportes PE-04 del 2011 al 2024.ipynb`
2. Ejecutar en orden secuencial `EDA Panel_Matriz Pertinencia Industria 2011_2024.ipynb`

Cada notebook carga directamente los datasets desde GitHub y genera los resultados presentados en el TFM.

---

## 📁 Datasets

Los datasets utilizados se encuentran en un repositorio independiente:

🔗 https://github.com/fabioar28/TFM_HelioAranda/tree/ccf7ce55aa44b4b81bcf49e94a41b77fd0df4c07/Data

- **Reporte PE-04 (2011–2024).csv**  
  Información histórica de matrícula, certificación y deserción.
- **Panel_Matriz Pertinencia Industria (2011–2024).csv**  
  Indicadores de egresados, vinculación laboral, contratos de aprendizaje, demanda social y nivel de pertinencia.

Los datos han sido procesados y **anonimizados**, y se utilizan exclusivamente con fines académicos.

---

## 📌 Nota final

Este repositorio tiene como objetivo **garantizar la reproducibilidad, transparencia y trazabilidad** de los resultados presentados en el Trabajo Fin de Máster, así como servir de referencia para futuros estudios en analítica educativa y toma de decisiones institucionales.

Trabajo de Fin De Master Por **Helio Fabio Aranda Murillo** 
