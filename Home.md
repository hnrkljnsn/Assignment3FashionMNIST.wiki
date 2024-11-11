**Welcome to the wiki for assignment 3 in the course Machine Learning!**

# Hyperparameters and Justifications

### Number of Hidden Layers:
Two hidden layers were used. This allows the model to capture more complex features compared to a single hidden layer.

### Number of Neurons in Hidden Layers:
   - The first layer has 128 neurons to capture a large variety of features.
   - The second layer has 64 neurons, reducing dimensionality while retaining important features.

### Activation Function: 
ReLU (Rectified Linear Unit) was chosen for the hidden layers because it helps in addressing the vanishing gradient problem and accelerates convergence.

### Output Layer Activation: 
Softmax was used because it converts the outputs into probabilities for multi-class classification.

### Optimizer: 
Adam was chosen due to its adaptive learning rate capabilities and robustness in handling sparse gradients.

### Loss Function: Categorical cross-entropy was used as the dataset involves multi-class classification.

### Epochs: 
The model was trained for 20 epochs to balance training time and performance.

### Batch Size: 
A batch size of 64 was used as it provides a balance between computational efficiency and model performance.

### Validation Split: 
20% of the training data was reserved for validation to monitor overfitting during training.

### Input Features: 
The images were normalized to values between 0 and 1 to improve the training process and ensure the model learns effectively.

*The hyperparameters were chosen after experimenting and observing their performance trends.*

# Work

### Jupyter Notebook

I obtained a lot of errors trying to use the tensorflow library in jupyter notebook. After some research I found out that the numpy version that was currently in my notebook did not support the current version of tensorflow. I had to use the `!pip` commands in separate cells to downgrade the version to one that was compatible.

### Dataset

I struggled a bit with finding the correct dataset, but after a little bit of research i realized that i could import it directly in python using the lines:

`import tensorflow as tf`

`from tensorflow.keras.datasets import fashion_mnist`

`(x_train, y_train), (x_test, y_test) = fashion_mnist.load_data()`
