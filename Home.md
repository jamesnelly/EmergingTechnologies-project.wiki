### The MODEL 

The idea with the model is to train it  with the MNIST dataset so that it can distinguish hand written digit's Drawn by the user.

## Training my Model
I trained my model with the help of this [LINK](https://www.youtube.com/watch?v=n5a0WBIQitI) I adapted the code and had to change some elements [LINK ALSO](https://web.microsoftstream.com/video/ff23f2f8-5b27-48de-8289-4dae6e2d0f83?referrer=https:%2F%2Flearnonline.gmit.ie%2Fcourse%2Fview.php%3Fid%3D135)

## Layers
* Layers are the fundamental building block of keras models. There are a wide variety of layers for keras.I setup a 2 layer Neural network

## Model 
* The core data structure of Keras is a model, a way to organize layers. The simplest type of model is the Sequential model. This is the way I constructed my model

## Activation
* The rectified linear activation function is a piecewise linear function that will output the input directly if is positive, otherwise, it will output zero. I implemented the relu activation fuction in my first layer
Softmax outputs sum to 1 makes great probability analysis. I implemented the the softmax activation fuction in my second layer

## Loss
* The loss is calculated using loss function , I used categorical_crossentropy fuction calculate my loss 

## Fit
* Is where you will train your model on the dataset in my case traing off the mnist dataset 

## Epoch
* Is the number of iterations that its goes through's the dataset

![Image description](https://s3.amazonaws.com/keras.io/img/keras-logo-2018-large-1200.png)
 The module we used to train the model was keras [LINK](https://keras.io/)
 
  Keras is an API designed for human beings, not machines. Keras follows best practices for reducing cognitive load: it offers consistent & simple APIs, it minimizes the number of user actions required for common use cases, and it provides clear and actionable feedback upon user error.

![Image description](https://miro.medium.com/max/663/1*VAjYygFUinnygIx9eVCrQQ.png)

 I used the mnist dataset as it has a large database of handwritten digits. it is widely used for training various image processing systems [LINK](http://yann.lecun.com/exdb/mnist/)

![Image description](https://upload.wikimedia.org/wikipedia/commons/thumb/1/11/TensorFlowLogo.svg/2000px-TensorFlowLogo.svg.png)
## Tensorflow 
   It is an open source artificial intelligence library, using data flow graphs to build models.
   i am using tensorflow for its classification purpose's for the handwritten digit's. [LINK](https://www.tensorflow.org/)

   


