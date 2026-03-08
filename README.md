# TelecomX Latam - Parte 2

<img src='https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54'> ![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white) ![Seaborn](https://img.shields.io/badge/Seaborn-blue?style=for-the-badge&logo=seaborn&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-%23ffffff.svg?style=for-the-badge&logo=Matplotlib&logoColor=black) ![Google Colab](https://img.shields.io/badge/Google%20Colab-%23F9A825.svg?style=for-the-badge&logo=googlecolab&logoColor=white) 

Este proyecto desarrolla un sistema de predicción proactiva para identificar clientes en riesgo de cancelar sus servicios de telecomunicaciones. Utilizando técnicas de Machine Learning, logramos identificar patrones clave y generar un modelo con alta capacidad de detección.

## 🚀 Resumen del Proyecto
Actualmente, la empresa enfrenta una tasa de cancelación del **26.5%** (1 de cada 4 clientes). El objetivo fue crear un modelo que permitiera a la empresa actuar antes de que el cliente solicite la baja.

### 🛠️ Tecnologías y Procesamiento
* **Lenguaje:** Python
* **Librerías:** Pandas, Scikit-learn, Seaborn, Imbalanced-learn (SMOTE).
* **Preprocesamiento:** Normalización, One-Hot Encoding y manejo de colinealidad.
* **Balanceo de datos:** Se aplicó **SMOTE** para equilibrar la clase de cancelaciones.

## 📈 Resultados del Modelo
Tras comparar diversos algoritmos (Random Forest, Decision Tree, XGBoost), el modelo de **Regresión Logística** fue seleccionado como el "Champion" debido a su equilibrio entre estabilidad y capacidad de detección.

* **Recall:** 77.6% (Identifica a 8 de cada 10 clientes en riesgo).
* **Validación:** Se realizó validación cruzada (K-Fold) para asegurar la capacidad de generalización.

![Comparativa de Modelos](https://i.imgur.com/fYRE6pT.png)
![Comparativa de Modelos con KFold](https://i.imgur.com/zjCjmC9.png)

## 🔍 Hallazgos Clave (Variables Relevantes)
El análisis de coeficientes reveló que los factores que más impulsan la cancelación son:
1. **Tipo de Contrato:** Los contratos mes a mes son el mayor riesgo.
2. **Método de Pago:** El pago mediante "Electronic Check" presenta mayores fricciones.
3. **Servicios Adicionales:** La falta de seguridad online y soporte técnico aumenta la probabilidad de fuga.

![Importancia de Variables](https://i.imgur.com/FcwvFtf.png)

## 💡 Recomendaciones de Negocio
* **Migración de Contratos:** Incentivar el paso de contratos mensuales a anuales.
* **Automatización de Pagos:** Promover el cargo automático para reducir fallos en "Electronic Check".
* **Fidelización:** Fortalecer la oferta de servicios de seguridad y soporte en clientes de fibra óptica.

---
Este proyecto es la segunda parte de un análisis realizado en el siguiente repositorio:
![TelecomX Latam - Parte 1](https://github.com/RolandVizz/challenge_telecomx_parte1)
