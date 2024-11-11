# Hyperparameters and Justifications

1. **Number of Hidden Layers**: Two hidden layers were used. This allows the model to capture more complex features compared to a single hidden layer.

2. **Number of Neurons in Hidden Layers**:
   - The first layer has 128 neurons to capture a large variety of features.
   - The second layer has 64 neurons, reducing dimensionality while retaining important features.

3. **Activation Function**: ReLU (Rectified Linear Unit) was chosen for the hidden layers because it helps in addressing the vanishing gradient problem and accelerates convergence.

4. **Output Layer Activation**: Softmax was used because it converts the outputs into probabilities for multi-class classification.

5. **Optimizer**: Adam was chosen due to its adaptive learning rate capabilities and robustness in handling sparse gradients.

6. **Loss Function**: Categorical cross-entropy was used as the dataset involves multi-class classification.

7. **Epochs**: The model was trained for 20 epochs to balance training time and performance.

8. **Batch Size**: A batch size of 64 was used as it provides a balance between computational efficiency and model performance.

9. **Validation Split**: 20% of the training data was reserved for validation to monitor overfitting during training.

10. **Input Features**: The images were normalized to values between 0 and 1 to improve the training process and ensure the model learns effectively.

These hyperparameters were chosen after experimenting with smaller models and observing their performance trends.