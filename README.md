# Handwritten Digit Recognition using CNN (MNIST)

## 1. Problem Description
This project aims to build a Deep Learning model to classify handwritten digits (0-9) from the famous **MNIST** dataset. Using Convolutional Neural Networks (CNN), we demonstrate how different architectures and optimizers affect the performance and accuracy of digit recognition.

## 2. Dataset Link
The project utilizes the real-world **MNIST** dataset. 
* **Source:** The dataset is automatically downloaded via the `torchvision.datasets` library.
* **Link:** [MNIST Dataset Details (Yann LeCun)](http://yann.lecun.com/exdb/mnist/)
* **Preprocessing Applied:** * **Data Augmentation:** Random Rotation (10 degrees) to improve model robustness.
    * **Normalization:** Scaled pixel values to a range of [-1, 1].
    * **Partitioning:** 60,000 images for training and 10,000 images for testing.

## 3. Project Requirements Implemented
- **Model Architecture:** Custom CNN with `Conv2d`, `MaxPool2d`, and `Linear` layers.
- **Enhancements (Req 4):** - **Dropout (0.25):** To prevent overfitting.
    - **Batch Normalization:** To speed up training and stabilize the learning process.
- **Experimentation (Req 7):** Conducted two experiments by varying the **Optimizers** (SGD vs Adam) and **Architecture** (Baseline vs Enhanced).
- **Visualization (Req 8):** Plotted Training vs. Validation Loss and Accuracy curves for both experiments.

## 4. Results & Comparison (Requirement 9)
The following table summarizes the performance of the two experiments after 5 epochs:

| Model | Optimizer | Key Features | Test Accuracy | Test Loss |
| :--- | :---: | :---: | :---: | :---: |
| **Model A (Baseline)** | SGD | Simple CNN | **99.04%** | 0.0288 |
| **Model B (Enhanced)** | Adam | BatchNorm + Dropout | **99.24%** | 0.0246 |

### Training Visualization
The following curves show the learning progress for both models:

![Training Results](results.png) 
*(Note: Ensure you upload your results image and name it 'results.png' in the repository)*

## 5. Instructions for Running the Project
1. Open Google Colab or any Jupyter environment.
2. Clone this repository or download the `.ipynb` file.
3. Install the required libraries if not available:
   ```bash
   pip install torch torchvision matplotlib
