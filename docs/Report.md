---
title: Report di Progetto - Machine Learning
date: 2026-12-17
tags:
  - machine-learning
  - report
  - ensemble-learning
status: in-corso
---
# Report di Progetto: [Progetto ML 2026-2027]

> **Autori:** Andrea Del Pezzo
> 
> **Repository:** [https://github.com/delpez/Progetto-Machine-Learning-2026-2027] 
> 
> **Slide di presentazione:** [slides.pdf](slides/presentazione.pdf) *(aggiorna il percorso quando carichi le slide)*

---

## 1. Descrizione del Problema

- **Contesto:** [In quale ambito nasce il problema? Es. sanità, finanza, cyber-security, classificazione tabellare.]
- **Obiettivo:** [Cosa vogliamo predire o classificare? Tipo di task: classificazione binaria / multiclasse / regressione.]
- **Rilevanza:** [Perché è utile risolvere questo problema e chi beneficia delle predizioni.]
- **Criteri di successo:** [Quali metriche guidano la valutazione, es. F1-score, ROC-AUC, Recall, e perché.]

---

## 2. Descrizione del Dataset

- **Fonte:** [Nome dataset, URL o riferimento.]
- **Dimensioni:** `[N]` istanze (righe) × `[M]` feature (colonne)
- **Variabile target:** `[nome_colonna]`
  - Distribuzione delle classi: [Es. Classe 0: XX%, Classe 1: YY% — segnala eventuali sbilanciamenti.]
- **Tipologia di feature:** [Numeriche, categoriche, testuali, temporali.]
- **Valori mancanti e anomalie:** [Breve nota su NaN, duplicati o outlier riscontrati.]

| Feature | Tipo | Descrizione | Valori mancanti (%) |
| :--- | :--- | :--- | :--- |
| `feature_1` | Numerica | ... | 0% |
| `feature_2` | Categorica | ... | 2.1% |

---

## 3. Soluzioni allo Stato dell'Arte

Sintesi di lavori precedenti, benchmark o approcci comuni applicati allo stesso dataset o a problemi analoghi.

| Riferimento / Metodo | Modello / Approccio | Metrica riportata | Note / Limiti |
| :--- | :--- | :--- | :--- |
| [Autore, Anno] | ... | ... | ... |
| Baseline di riferimento | ... | ... | ... |

- **Spunti adottati:** [Cosa avete ripreso dalla letteratura.]
- **Gap o margini di miglioramento:** [Cosa volete migliorare o confrontare con il vostro lavoro.]

---

## 4. Metodologie di Pre-processing e Analisi dei Dati (EDA)

### 4.1 Esplorazione dei Dati (EDA)
- [Principali osservazioni da distribuzioni, correlazioni, bilanciamento delle classi.]
- *(Inserisci eventuali grafici salvati in `reports/`)*:  
  `![Distribuzione delle classi](../reports/class_distribution.png)`

### 4.2 Pulizia e Trasformazioni
- **Gestione valori mancanti:** [Es. imputazione con mediana/moda, rimozione righe/colonne.]
- **Gestione outlier:** [Es. clipping, IQR, nessuna rimozione.]
- **Encoding categoriche:** [Es. `OneHotEncoder`, encoding nativo di CatBoost/LightGBM.]
- **Scaling / Normalizzazione:** [Es. `StandardScaler` dove necessario.]
- **Feature engineering / selection:** [Nuove feature create o feature scartate.]

### 4.3 Strategia di Validazione
- **Split:** [Es. 80% train / 20% test stratificato (`StratifiedKFold`, `k=5`).]
- **Prevenzione data leakage:** [Es. trasformazioni incapsulate in `Pipeline` di `scikit-learn`.]
- **Seed fissato:** `random_state=42`

---

## 5. Motivazioni sulla Scelta dei Modelli Utilizzati

Spiega perché sono state scelte queste famiglie di modelli per confrontare compromessi tra accuratezza, varianza, bias e interpretabilità:

- **Bagging** (`BaggingClassifier`, `RandomForestClassifier`, `ExtraTreesClassifier`):  
  [Riduzione della varianza, robustezza su dati rumorosi.]
- **Boosting** (`AdaBoostClassifier`, `GradientBoostingClassifier`, `HistGradientBoostingClassifier`, `XGBoost`, `LightGBM`, `CatBoost`):  
  [Riduzione sequenziale del bias, ottime prestazioni su dati tabellari.]
- **Stacking / Voting** (`StackingClassifier`, `VotingClassifier`):  
  [Combinazione di modelli eterogenei tramite meta-modello per migliorare la generalizzazione.]
- **Modelli basati su regole (`wittgenstein` — `RIPPER`, `IREP`):**  
  [Interpretabilità diretta tramite regole `IF-THEN`, confronto tra modelli "scatola nera" e modelli trasparenti (o uso come surrogato interpretabile).]

---

## 6. Analisi dei Risultati

### 6.1 Tabella Comparativa

| Modello | Accuracy | Precision | Recall | F1-score | ROC-AUC | Tempo training (s) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Random Forest | ... | ... | ... | ... | ... | ... |
| XGBoost | ... | ... | ... | ... | ... | ... |
| LightGBM | ... | ... | ... | ... | ... | ... |
| CatBoost | ... | ... | ... | ... | ... | ... |
| Stacking | ... | ... | ... | ... | ... | ... |
| RIPPER (`wittgenstein`) | ... | ... | ... | ... | ... | ... |

### 6.2 Confusion Matrix

![Confusion Matrix - Miglior Modello](../reports/confusion_matrix.png)

- [Commento sugli errori principali: falsi positivi vs falsi negativi e impatto sul problema.]

### 6.3 Grafici e Confronti

![Confronto Metriche / Curve ROC](../reports/model_comparison.png)

- **Feature Importance / Regole estratte:**  
  [Quali variabili incidono di più? Esempio di regole prodotte da `RIPPER` / `IREP`.]
- **Discussione critica:** [Quale modello vince e perché? Ci sono segni di overfitting o underfitting?]

---

## 7. Conclusioni e Sviluppi Futuri

### Conclusioni
- [Riassunto dei risultati principali e risposta all'obiettivo iniziale.]
- [Bilanciamento osservato tra performance (es. Boosting/Stacking) e interpretabilità (es. `wittgenstein`).]

### Sviluppi Futuri
- [Ottimizzazione iperparametri (es. GridSearch / Optuna).]
- [Raccolta di nuovi dati o feature engineering più approfondito.]
- [Explainability aggiuntiva (es. SHAP) o deploy del modello salvato in `models/`.]
