### Jupyter Notebook

I obtained a lot of errors trying to use the tensorflow library in jupyter notebook. After some research I found out that the numpy version that was currently in my notebook did not support the current version of tensorflow. I had to use the `!pip` commands in separate cells to downgrade the version to one that was compatible.

### Dataset

I struggled a bit with finding the correct dataset, but after a little bit of research i realized that i could import it directly in python using the lines:

`import tensorflow as tf`

`from tensorflow.keras.datasets import fashion_mnist`

`(x_train, y_train), (x_test, y_test) = fashion_mnist.load_data()`