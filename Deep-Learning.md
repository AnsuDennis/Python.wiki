Deep Learning is most existing and powerful branch of machine learning. ~ models can b used for variety of complex tasks: 

* artificial neural n/w for regression and classification
* convolutional neural n/w for computer vision
* recurrent neural n/w for time series analysis
* self organizing maps for feature extraction
* deep Boltzmann m/c for recommendation s/m
* auto encoders for recommendation s/m

Geoffrey Hinton - Godfather of Deep Learning . Deep learning is to replicate the human brain so we need to recreate neuron

## Neuron 
~ is the basic building block of artificial neural n/w. 

In human brain, dendrites r receivers for signals for neuron and axon are transmitters of signal for neuron.
synapse - transmission of signal from axons to dendrites (#**todo **check it)
inputs = for humans its senses (ear,nose,skin,eyes,taste) = for DL input values or variables(independent variable) 
passing this input to neuron is synapse in DL 
Standardize or normalize the independent  variables based on the situation 
output value can b continuous(price), integer or categorical 

weights r how neural n/w learns. they get adjusted by training - gradient, descend & backpropagation come to play depending on them 
 neuron takes added of all weighted sum 

## Activation Function 
1. Threshold function 
 if value is less than 0, then threshold func passes 0. if value is greater than or equal to 0, then threshold func passes 1. 

2. Sigmoid function
 Is smooth gradual progressions  
x = value of weighted sum

3. Rectifier function
one of the most used func 

4. Hyperbolic tangent(tanh)
similar to Sigmoid. however the values go below 0

assuming the DV is binary then we can use either threshold or sigmoid function 

we might apply rectifier function in hidden layer and sigmoid function in output layer 

## How neural n/w work
consider we have area, bedrooms, distance to city & age of property as inputs. NN needed to calculate price 

## How neural n/w learn
cost function = sum of 1/2 * (y hat - y) ^ 2 where y hat is predicted o/p and y is actual o/p
for NN to learn backpropagation is needed. It happens when error(diff of y hat & y) is back propagated and weights are adjusted accordingly

## Gradient Descent 
curse of dimensionality - 

## Stochastic Gradient Descent 
mini batch gradient descent b/w Gradient Descent & Stochastic Gradient Descent   

## Backpropagation 

training the ANN with Stochastic Gradient Descent 

* Step 1: Randomly initialize the weights to small numbers close to 0(bot not 0)
* Step 2: input the 1st observation of ur dataset in the i/p layer each feature in 1 i/p node
* Step 3: forward propagation - from left to right, the neurons r activated in a way that the impact of each neuron's activation is lmted by the weights. Propagate the activations until getting the predicted result y. 
* Step 4: compare the predicted result to the actual result. Measure the generated error
* Step 5: back propagation - from right to left, the error is back propagated. Update the weights according to how much they r responsible for the error. the learning rate decides by how much we update the weights
* Step 6: Repeat steps 1 to 5 & update the weights after each observation(reinforcement learning). Or repeat steps 1 to 5 but update the weight only after a batch of observations(batch learning)
* Step 7: When the whole training set passes through the ANN, that makes an epoch. Redo more epochs.


# Convolutional Neural Network 

Yann Lecun grand father of Convolutional Neural Network 

### Step 1: Convolution
Basically combines integration of 2 funcs and shows how 1 func changes another 
feature detector - v r using 3 by 3. (filter , kernel)
stride here one pixel. 

input image x feature detector = feature map (convolved feature/activation map). This is to make image smaller. faster 7 x 7 input + 3 x 3 detector = 5 x 5 feature map

we create many feature maps to obtain our 1st convolution layer

### Step 1(B) - ReLU layer 

### Step 2: Max Pooling
v take feature map and then apply pooling (downsampling)> take max of 2 x 2 matrix with stride of 2 pixels > by pooling v disregarding information > max of values r taken so v r according for any distortion > we r reducing size and parameters by 75 % here > v r removing overfitting also by removing insignificant data 

### Step 3: Flattening
pooled feature map will b taken and flattened to 1 column vector.  

### Step 4: Full Connection 
o/p neurons learn which of fully connected neurons to listen to 

### Summary
We applied filters(feature detectors) on the input image to create feature map. This comprise our convolution layer on top of which we applied ReLu to remove any linearity or increase non-linearity. Then we applied pooling layer to the convolutional layer to convert every feature map to pooled feature map. There r many advantages of pooled feature map 
* by pooling v disregarding insignificant information while preserving main features
* max of values r taken so v r according for any distortion
* we r reducing size and parameters of the initial image
* v r removing overfitting also by removing insignificant data 
we flatten this pooled feature map into one long vector and input it to artificial neural network. This fully connected neural network is trained by forward and backward propagation. Not only the weights r trained but the feature detectors r adjusted. in the end u have fully functional ANN   

### softmax & Cross-Entropy
Softmax function when applied to the CNN output will converts them to values b/w 0 and 1 which will adds up to 1. It comes in hand with 
cross-entropy function. 

classification error - did NN get it right or not. It is not a good measure of performance especially for back propagation  
mean squared error -   sum of squared errors (actual result 1 or 0 - predicted result) ^ 2
cross - entropy : will help NN get to optimal state. It is only works(preferred) for classification. If  regression use mean squared error

https://rdipietro.github.io/friendly-intro-to-cross-entropy-loss/