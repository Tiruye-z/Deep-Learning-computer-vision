Deep Learning and Computer Vision Projects

Overview

This repository contains practical projects exploring Machine Learning, Deep Learning, and Computer Vision using Python, TensorFlow, Keras, and OpenCV.

The projects demonstrate image classification, neural network development, image preprocessing, object detection, and model evaluation using established datasets and computer vision techniques.

Projects

1. Fashion-MNIST Image Classification

Notebook: Image_Manipulation (1).ipynb and Image_Manipulation (2).ipynb

Technologies: Python, TensorFlow, Keras, NumPy, Matplotlib

Description:

Developed a neural network model to classify grayscale clothing images from the Fashion-MNIST dataset.

The dataset contains 70,000 images across 10 clothing categories, with each image measuring 28 × 28 pixels.

Implementation:

* Loaded and explored the Fashion-MNIST dataset.
* Normalized image pixel values between 0 and 1.
* Built a Sequential Neural Network using Keras.
* Implemented Flatten and Dense layers with ReLU activation.
* Trained the model for 10 epochs using the Adam optimizer.
* Evaluated model performance using test accuracy and loss.
* Visualized predictions against actual labels.

Testing and Evaluation:

* Evaluated the model using 10,000 test images.
* Compared predicted labels against actual labels.
* Visualized correct and incorrect predictions.
* Examined prediction probabilities across all 10 categories.

2. CIFAR-10 Image Classification Using CNN

Notebook: Image_Classification.ipynb

Technologies: Python, TensorFlow, Keras, CNN, NumPy, Matplotlib

Description:

Implemented a Convolutional Neural Network (CNN) to classify color images into 10 different categories using the CIFAR-10 dataset.

The dataset contains 60,000 color images, each measuring 32 × 32 pixels.

Image Categories:

* Airplane
* Automobile
* Bird
* Cat
* Deer
* Dog
* Frog
* Horse
* Ship
* Truck

Implementation:

* Loaded and explored the CIFAR-10 dataset.
* Converted categorical labels into one-hot encoded representations.
* Normalized image pixel values.
* Developed a CNN architecture using convolutional and max-pooling layers.
* Implemented Flatten and Dense layers.
* Applied Dropout to help reduce overfitting.
* Trained the model for 10 epochs.
* Used Adam optimization and categorical crossentropy loss.

Testing and Evaluation:

* Evaluated the trained model using the independent test dataset.
* Tested predictions using an external dog image.
* Resized the external image to match the model input dimensions.
* Generated class predictions and ranked the five most likely categories.

3. Face and Eye Detection Using OpenCV

Notebook: classifier.ipynb

Technologies: Python, OpenCV, Haar Cascade Classifiers, Matplotlib

Description:

Developed a computer vision implementation using OpenCV Haar Cascade classifiers to detect human faces and eyes in images.

The project explores image processing, object detection, and visual verification.

Implementation:

* Imported and processed images using OpenCV.
* Loaded pre-trained Haar Cascade classifiers for face and eye detection.
* Implemented separate face and eye detection functions.
* Used detectMultiScale() to identify potential face and eye regions.
* Drew bounding boxes around detected regions.
* Combined face and eye detection.
* Visualized processed images using Matplotlib.

Testing and Evaluation:

* Tested face detection using images containing faces.
* Tested face detection against images without faces.
* Tested eye detection against images without visible faces or eyes.
* Examined false detections using non-human images.
* Saved processed detection results.

* 4. Character-Level Text Generation Using LSTM

Notebook: Text_Generation.ipynb

Technologies: Python, TensorFlow, Keras, NumPy, Matplotlib

Description:

Developed a character-level text generation model using Long Short-Term Memory (LSTM), a type of Recurrent Neural Network (RNN), to learn patterns and relationships within textual data.

The model uses the document Trading with Mexico.txt as its training dataset. It learns character sequences and predicts the next character based on previously observed text, allowing it to generate new text resembling the structure and patterns of the original document.

Implementation:

* Loaded and preprocessed textual data from the source document.
* Converted all text to lowercase and removed numerical digits.
* Created a vocabulary of unique characters.
* Developed character-to-integer and integer-to-character mappings.
* Generated training sequences using a sequence length of 60 characters and a step size of 10.
* Applied one-hot encoding to represent input and output characters.
* Implemented an LSTM neural network with 128 units.
* Used a Dense output layer with Softmax activation to predict the probability of the next character.
* Configured RMSprop as the optimizer with a learning rate of 0.01.
* Trained the model for 50 epochs using categorical crossentropy loss.
* Implemented ModelCheckpoint to save model checkpoints during training.

Text Generation and Testing:

* Loaded a saved model checkpoint.
* Selected a random 59-character sequence from the original text as the starting input.
* Predicted the next character using the trained LSTM model.
* Implemented probability-based character sampling to generate text.
* Generated up to 400 new characters sequentially.
* Used previously generated characters as input for subsequent predictions.

Model Evaluation:

* Monitored training loss across 50 epochs.
* Visualized training loss using Matplotlib.
* Saved model checkpoints to preserve training progress.
* Evaluated text generation qualitatively by examining the generated sequences and their similarity to the original text patterns.

Key Learning Outcomes:

* Recurrent Neural Networks (RNNs).
* Long Short-Term Memory (LSTM) architecture.
* Character-level language modeling.
* Sequential data preprocessing.
* One-hot encoding.
* Categorical crossentropy.
* Probability-based sampling.
* Text generation using Deep Learning.

Technologies and Tools

Category	Technologies
Programming Language	Python
Deep Learning	TensorFlow, Keras
Computer Vision	OpenCV
Neural Networks	CNN, Dense Neural Networks
Data Processing	NumPy
Data Visualization	Matplotlib
Datasets	Fashion-MNIST, CIFAR-10

Installation

Clone the repository:

git clone <your-repository-url>
cd <repository-name>

Install the required libraries:

pip install tensorflow numpy matplotlib opencv-python scikit-image

For the OpenCV project, ensure the required Haar Cascade XML files and sample images are available in the appropriate directories.

Running the Projects

1. Install the required dependencies.
2. Open the desired .ipynb notebook using Jupyter Notebook, JupyterLab, or Google Colab.
3. Execute the notebook cells sequentially.
4. Review the training results, model evaluations, predictions, and visualizations.

Learning Objectives

Through these projects, I explored:

* Fundamentals of Deep Learning.
* Neural Network architecture and training.
* Convolutional Neural Networks.
* Image preprocessing and normalization.
* Multi-class image classification.
* Face and eye detection.
* Model evaluation and prediction.
* Computer vision techniques using OpenCV.

Future Improvements

* Experiment with deeper CNN architectures.
* Improve classification performance through hyperparameter tuning.
* Introduce confusion matrices, precision, recall, and F1-score.
* Explore transfer learning with pre-trained models.
* Extend object detection capabilities to additional image categories.
