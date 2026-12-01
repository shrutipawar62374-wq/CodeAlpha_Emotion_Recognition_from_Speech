# Emotion Recognition from Speech Using Machine Learning

## 1. Project Overview
Emotion Recognition from Speech is a Machine Learning project that identifies human emotions using speech-related features. It uses Mel-Frequency Cepstral Coefficients (MFCC) and other audio features to classify different emotions.

## 2. Objective
The main objective of this project is to develop a Machine Learning model that recognises emotions such as happiness, sadness, anger, fear, calmness and neutrality from speech features.

## 3. Dataset Description
**Dataset Name:** `02_Speech_Emotion_MFCC_Sample.csv`

The dataset contains 30 sample records with 17 columns.

It includes:
- Sample ID
- Emotion
- MFCC Features (MFCC_1 to MFCC_13)
- Mean Pitch
- Mean Energy

The `Emotion` column is the target variable.

The dataset contains the following emotion categories:
- Neutral
- Calm
- Happy
- Sad
- Angry
- Fearful

**Note:** This sample dataset already contains extracted MFCC and audio features. It does not contain raw audio recordings.

## 4. Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## 5. Machine Learning Algorithms
The following algorithms are used:
1. Logistic Regression
2. Support Vector Machine (SVM)
3. Random Forest

## 6. Project Workflow
1. Import the required Python libraries.
2. Load the speech emotion dataset.
3. Explore and understand the dataset.
4. Separate input features and emotion labels.
5. Split the dataset into training and testing data.
6. Train the Machine Learning models.
7. Predict emotions using the trained models.
8. Evaluate and compare model performance.
9. Display the emotion classification results.

## 7. Model Evaluation
The models are evaluated using:
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

## 8. Expected Output
The model predicts the emotion category based on the given MFCC and other speech-related features.

## 9. Conclusion
This project demonstrates how Machine Learning can be used to recognise human emotions from speech-related features. It provides practical knowledge of audio features, classification algorithms, model training and evaluation.

## 10. Project Files
- `02_Speech_Emotion_MFCC_Sample.csv` – Dataset
- `emotion_recognition.ipynb` – Python implementation
- `Project_Explanation.docx` – Project documentation
- `README.md` – Project information

## 11. Limitations
This project uses a small sample dataset with already extracted audio features. Its results may not represent real-world speech emotion recognition performance. A larger raw audio dataset and deep learning models such as CNN, RNN or LSTM can be explored for further improvement.

## 12. Internship
**CodeAlpha Machine Learning Internship – Task 2**
