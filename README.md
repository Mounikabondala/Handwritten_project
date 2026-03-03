# Handwritten Digit Recognition

This project builds a Convolutional Neural Network (CNN) to recognize handwritten digits (0–9) using the MNIST dataset. The model learns patterns from grayscale images of digits and accurately predicts unseen samples.

---

## 📌 Dataset

- **MNIST Handwritten Digits Dataset**
- 70,000 grayscale images of size 28×28  
- 60,000 training images and 10,000 test images  
- Loaded directly from `tensorflow.keras.datasets`

---

## 🛠️ Technologies Used

- Python  
- TensorFlow / Keras  
- NumPy  
- Matplotlib  
- Google Colab (for development and training)

---

## 🧠 Model Architecture

The model is a Convolutional Neural Network (CNN) consisting of:

- 2 Convolutional layers  
- 2 MaxPooling layers  
- Flatten layer  
- Fully connected Dense layers  
- Dropout for regularization  
- Softmax output layer for multi-class classification (10 digits)

---

## 📊 Model Performance

- **Test Accuracy:** **0.9902 (99.02%)**

This indicates that the model correctly classifies 99 out of 100 handwritten digits on unseen test data.

---

## 📁 Project Files

- **digit_recognition.ipynb** – Training and evaluation notebook  
- **digit_cnn_model.keras** – Saved trained model (native Keras format)  
- **sample_predictions.png** – Visualization of sample predictions  

---

## ▶️ How to Run the Project

1. Open **Google Colab**: https://colab.research.google.com  
2. Upload `digit_recognition.ipynb`  
3. Run all cells in order  
4. The MNIST dataset will download automatically  
5. The trained model will be saved as `digit_cnn_model.keras`

---

## 🎯 Learning Outcomes

- Understanding of CNN fundamentals  
- Image preprocessing and normalization  
- Model training and evaluation  
- Saving and loading deep learning models  
- Visualization of predictions

---

## 🔮 Future Improvements

- Try a deeper CNN architecture  
- Experiment with data augmentation  
- Test on custom handwritten digit images  
- Deploy as a web app using Flask or Streamlit