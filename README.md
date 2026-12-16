# Handwritten Digit Recognition Using Artificial Neural Networks

## Project Overview

This project implements a Handwritten Digit Recognition system using Artificial Neural Networks (ANN), TensorFlow and Keras.

The system uses the MNIST dataset to classify handwritten digits from 0 to 9. Four different ANN architectures are trained and compared to study their performance.

An interactive Gradio interface allows users to draw handwritten digits and receive predictions with confidence scores.

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Seaborn
- Gradio
- Pillow

## Dataset

The project uses the MNIST handwritten digit dataset.

| Description | Details |
|---|---|
| Training images | 60,000 |
| Testing images | 10,000 |
| Image dimensions | 28 × 28 pixels |
| Input features | 784 |
| Output classes | 10 (0–9) |

## Data Preprocessing

- Loaded the MNIST dataset.
- Normalized pixel values between 0 and 1.
- Converted 28 × 28 images into 784-dimensional input vectors.
- Prepared training, validation and testing datasets.

## ANN Model Architecture

Four ANN architectures were implemented and compared. Model C was selected based on validation accuracy.

| Layer | Configuration |
|---|---|
| Input Layer | 784 neurons |
| Hidden Layer 1 | 128 neurons – ReLU |
| Hidden Layer 2 | 64 neurons – ReLU |
| Output Layer | 10 neurons – Softmax |

**Optimizer:** Adam

**Loss Function:** Sparse Categorical Crossentropy

**Training Epochs:** 5

**Batch Size:** 128

## Model Experimentation

Four ANN architectures were developed and compared.

The models were evaluated using validation accuracy and test performance.

The original experiment recorded the following test accuracy:

| Model | Test Accuracy |
|---|---:|
| Model A | 97.02% |
| Model B | 96.66% |
| Model C | 97.05% |
| Model D | 97.05% |

Model C achieved 97.05% test accuracy and the highest validation accuracy in the recorded experiment.

## Model Evaluation

The project includes:

- Training and validation accuracy graphs.
- Test loss and accuracy comparison.
- Confusion matrix.
- Classification report.
- Individual digit predictions.

## Project Screenshots

### 1. MNIST Dataset Samples

![MNIST Dataset Samples](screenshots/02_mnist_dataset_samples.png)

### 2. Training and Validation Accuracy

![Validation Accuracy](screenshots/03_validation_accuracy_by_epoch.png)

### 3. Test Accuracy Comparison

![Test Accuracy Comparison](screenshots/05_test_accuracy_comparison.png)

### 4. Interactive Gradio Application

The application allows users to draw digits and view predictions.

![Gradio Digit Prediction](screenshots/01_gradio_digit_prediction.png)

## Interactive Gradio Application

The project includes an interactive drawing interface.

Users can:

1. Draw a handwritten digit from 0 to 9.
2. Click the Predict button.
3. View the predicted digit.
4. See the prediction confidence score.
5. Clear the drawing and test another digit.

## How to Run

1. Clone this repository.
2. Install the required libraries.
3. Open the notebook in Google Colab or Jupyter Notebook.
4. Run the notebook cells in order.
5. Train and evaluate the ANN models.
6. Launch the Gradio interface.

Install dependencies:

```bash
pip install -r requirements.txt
```

## Future Improvements

- Experiment with Convolutional Neural Networks (CNN).
- Improve recognition of different handwriting styles.
- Explore model optimization and deployment.
- Evaluate performance on handwritten images beyond MNIST.

## Author

**Velluri Sazida**

B.Tech – Computer Science and Engineering

GitHub: [sazida6501](https://github.com/sazida6501)

