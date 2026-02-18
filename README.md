# Crop Recommendation System 🌾

A machine learning-based application designed to recommend the most suitable crops for cultivation based on soil analysis and environmental factors. The project features a deep neural network trained on soil data and an interactive GUI for real-time predictions.

## 🚀 Features

- **Soil Analysis**: Input Nitrogen (N), Phosphorous (P), and Potassium (K) levels.
- **Environmental Factors**: Considers temperature, humidity, pH value, and rainfall.
- **Smart Prediction**: Uses a Dense Neural Network (TensorFlow/Keras) to recommend the best crop.
- **Interactive UI**: User-friendly interface built with Gradio for easy interaction.
- **High Accuracy**: Trained model with optimized architecture for precise crop selection.

## 🛠️ Tech Stack

- **Language**: Python
- **Machine Learning**: TensorFlow, Keras, Scikit-learn
- **Data Processing**: Pandas, NumPy
- **Visualization**: Matplotlib, Seaborn
- **UI Framework**: Gradio

## 📁 Project Structure

```text
Hackout_24-main/
├── GUI.py                  # Main application script with Gradio interface
├── Train.ipynb             # Jupyter notebook for model training and evaluation
├── Crop_recommendation.csv # Dataset used for training
├── label.csv               # Encoded mapping of crop labels
├── model1.h5               # Trained TensorFlow model file
└── ppt.pptx                # Project presentation
```

## ⚙️ Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd Hackout_24-main
   ```

2. Install the required dependencies:
   ```bash
   pip install tensorflow gradio pandas numpy scikit-learn matplotlib seaborn
   ```

## 🖥️ Usage

Run the GUI application using the following command:

```bash
python GUI.py
```

Once the application is running, a local Gradio link will be generated. Open it in your browser to start predicting crops.

## 🧠 Model Architecture

The model is a Sequential Neural Network built using Keras with the following layers:
- **Input Layer**: 7 features (N, P, K, temperature, humidity, ph, rainfall)
- **Hidden Layers**: Dense layers with ReLU activation (32 -> 128 -> 256 -> 512 units)
- **Output Layer**: 22 classes with Softmax activation (representing different crop categories)

---
Developed as part of Hackout '24.
