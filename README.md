This model build for Indentify hard writting numbers (0-9).
use MNIST Datase And Convolution Neural Network(CNN)
this project was guided 


📌 Project HighlightsTask: 
Image Classification (10 Classes)
Dataset: MNIST Handwritten Digits
Model Type: Convolutional Neural Network (CNN)
Accuracy: ~99%

🚀🛠 Model Pipeline1.
Data PreprocessingImages are normalized from the range [0, 255] to [0, 1] to ensure faster training and better convergence.


2. ArchitectureThe model consists of a sequential stack of layers
:Conv2D: Extracts spatial features using 32 filters.
MaxPooling2D: Downsamples the feature maps (spatial size reduction).
Flatten: Bridges the gap between convolutional and dense layers.
Dense (Output): 10-way Softmax layer for digit probability.


💻 Quick StartTo run this project locally or in Google Colab:Python# 
1. Clone the repo
git clone https://github.com/Dilum435/Deep-Learning-MNIST.git

# 2. Load the notebook in Colab
# 3. Run all cells to Train & Predict

Training Performance
The model was trained for 5 epochs, achieving a steady decline in loss and an increase in accuracy.

Parameter 	  Configuration
Optimizer       Adam
Loss Function	  Sparse Categorical Crossentropy
Epochs	        5
Batch Size	    Default (32)
Training Images	60,000
Test Accuracy	  98% - 99%
