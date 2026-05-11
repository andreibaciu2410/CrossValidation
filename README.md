# Cross-Validation & Pipeline-uri pe date noi

Acest proiect implementează un sistem de diagnosticare a afecțiunilor cardiace utilizând algoritmi de Machine Learning. Proiectul trece prin toate etapele esențiale: preprocesarea datelor, optimizarea hiperparametrilor, evaluarea metricilor de performanță și crearea unui model ansamblu.

# Rezultate Obținute
Modelele au fost evaluate pe un set de test independent, obținând următoarele performanțe:

| Model | Accuracy | Precision (Clasa 1) | Recall (Clasa 1) | F1-Score |
| :--- | :---: | :---: | :---: | :---: |
| **Random Forest** | **1.0000** | 1.00 | 1.00 | 1.00 |
| **MLP** | **1.0000** | 1.00 | 1.00 | 1.00 |
| **Decision Tree** | **0.9854** | 1.00 | 0.97 | 0.99 |
| **Logistic Regression** | **0.8634** | 0.83 | 0.92 | 0.87 |

# Concluzii Teoretice
În context medical, am prioritizat Recall-ul pentru a minimiza riscul de Fals Negative (cazul tragic în care un pacient bolnav este trimis acasă ca fiind sănătos). Utilizarea unui model de tip "Consiliu" (Voting) combină precizia matematică a regresiei logice cu puterea de clasificare a arborilor de decizie pentru a oferi o siguranță sporită.