# Goal: 
    To make a Real-time Transaction Fraud Detector using Deep Learning (Autoencoders) and Isolation Forest(Machine Learning Ensemble Model) with latency less than <100 ms.

### Used 2 Fraud Detectors:
    - Autoencoders (Deep Learning)
    - Isolation Forest (Machine Learning)
  
### Download Dataset From:
[Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

### System Architecture:
    Transaction
        ↓
    Feature Scaling
        ↓
    Autoencoder → error score
        ↓
    Isolation Forest → anomaly score
        ↓
    Score Normalization
        ↓
    Score Fusion
        ↓
    Best Threshold
        ↓
    Fraud / Normal

### Install required libraries:
    pip install -r requirements.txt