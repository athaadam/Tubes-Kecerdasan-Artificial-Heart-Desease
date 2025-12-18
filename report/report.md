# Laporan Teknis Tugas Besar Kecerdasan Artifisial

## Dataset
Ukuran: 303 baris x 14 kolom
Kolom dan tipe data:
- age: int64
- sex: int64
- cp: int64
- trestbps: int64
- chol: int64
- fbs: int64
- restecg: int64
- thalach: int64
- exang: int64
- oldpeak: float64
- slope: int64
- ca: int64
- thal: int64
- target: int64
Distribusi kelas:
- 1: 165
- 0: 138

## Metodologi
Preprocessing numerik (imputasi median, standardisasi) dan kategorikal (imputasi modus, one-hot).
Model utama Logistic Regression dengan pencarian hyperparameter (C, penalty, solver) menggunakan Stratified K-Fold.

## Hasil
Model Terbaik:
- accuracy: 0.7869
- precision_macro: 0.8036
- recall_macro: 0.7760
- f1_macro: 0.7783
- precision_micro: 0.7869
- recall_micro: 0.7869
- f1_micro: 0.7869

Baseline DummyClassifier:
- accuracy: 0.6230
- precision_macro: 0.6194
- recall_macro: 0.6163
- f1_macro: 0.6164
- precision_micro: 0.6230
- recall_micro: 0.6230
- f1_micro: 0.6230

## Visualisasi
![dist_age.png](../outputs/plots/dist_age.png)
![dist_sex.png](../outputs/plots/dist_sex.png)
![dist_cp.png](../outputs/plots/dist_cp.png)
![dist_trestbps.png](../outputs/plots/dist_trestbps.png)
![dist_chol.png](../outputs/plots/dist_chol.png)
![dist_fbs.png](../outputs/plots/dist_fbs.png)
![dist_restecg.png](../outputs/plots/dist_restecg.png)
![dist_thalach.png](../outputs/plots/dist_thalach.png)
![dist_exang.png](../outputs/plots/dist_exang.png)
![dist_oldpeak.png](../outputs/plots/dist_oldpeak.png)
![correlation_heatmap.png](../outputs/plots/correlation_heatmap.png)
![confusion_LogReg.png](../outputs/plots/confusion_LogReg.png)
![roc_LogReg.png](../outputs/plots/roc_LogReg.png)
![confusion_Dummy.png](../outputs/plots/confusion_Dummy.png)
![roc_Dummy.png](../outputs/plots/roc_Dummy.png)
![learning_curve_LogReg.png](../outputs/plots/learning_curve_LogReg.png)

## Diskusi
Analisis kesalahan dilakukan melalui confusion matrix dan metrik F1 macro.
Keterbatasan mencakup potensi kebocoran data bila fitur turunan tidak hati-hati serta asumsi linearitas Logistic Regression.