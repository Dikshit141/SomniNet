# SomniNet🧠💤

SomniNet is a multi-modal, multi-task deep learning system designed for automated sleep analysis using polysomnography (PSG) signals.

## 🚀 Features

* Sleep Stage Classification (Wake, N1, N2, N3, REM)
* REM-based Dream Detection
* Obstructive Sleep Apnea (OSA) Screening
* Multi-modal input (EEG, EOG, EMG, Respiratory signals)
* Real-time capable inference

## 🧠 Architecture Overview

* Multi-scale CNN for feature extraction
* BiLSTM for temporal modeling
* Multi-head attention for temporal importance learning
* Multi-task heads for:

  * Sleep staging
  * Dream detection
  * OSA classification

## 📊 Performance

* Sleep staging accuracy: 88.0%
* Macro F1-score: 0.699
* Dream detection AUC: 0.976
* OSA detection F1-score: 0.639

## 📁 Datasets Used

* Sleep-EDF Expanded
* Sleep Heart Health Study (SHHS)

## ⚙️ Tech Stack

* Python
* PyTorch
* MNE
* NumPy, Pandas

## 🔧 Project Status

🚧 Code upload in progress. Full implementation will be added shortly.

## 📌 Future Improvements

* Transformer-based modeling
* Improved OSA detection with raw respiratory signals
* Explainability using attention visualization / Grad-CAM

## 👨‍💻 Author

Dikshit
