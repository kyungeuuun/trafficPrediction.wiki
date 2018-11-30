## Parameters
### Task parameters (decided for each task)
* Forecasting horizon: Predict speed after ~ hours ([1, 3, 6, 12])
* Sequence length: Predict using ~ sequences ([6, 12, 24])
* Image size: (Spatial information) Predict using neighbor links within ~ km radius. ([0.2, 0.5, 1, 2, 5])
* Model: DNN algorithm. ([LSTM, CNNLSTM, 2d-LSTM, 3d-CNN] + (temp models))
* Data type: Image generation method.

 1. 십의 자리
   * 1~: Highway (Not used now.) 
   * 2~: Urban1 (Gangnam area) 
   * 3~: Urban2 (Guro area)

 2. 일의 자리
   * ~0: 1d-vector (for LSTM, using only the target link's history) 
   * ~1: 1d-image (Using all neighbor links' history in depth 1 image)
   * ~2: 1d-image (same direction only) (Using the history of the neighbor links which has same driving direction with the target link in depth 1 image)
   * ~3: 4d-image (NEWS) (Dividing neighbor links by driving direction: North, East(Same), West(Opposite), South)
   * ~4, 5: 4d-image (InOut1, 2) (Dividing neighbor links by driving direction: Same, Opposite, Inflow, Outflow

### Fixed (not be changed)
* Normalization: Raw scale (All speed values will not be normalized.)
* Trajectory/Coordinates: All (Known coordinates are connected by linear interpolation.)

### Should be tuned (go HPO!); Related with DNN architecture

* LSTM: Input - LSTM - Activation(LSTM) - FC - Output(units=1)
* CNN-LSTM: Input - CNN(Conv1-Pooling-Act-Batchnorm-Conv2-Act-Batchnorm-Conv3-Act-Batchnorm) - Flatten - FC - LSTM - Act(LSTM) - FC - Output(units=1)

* Batch size: Default 64
* Max epoch: Default 30
* Optimizer: Default Adam
* Learning rate: Default 1e-04
* Batchnormalization: Default On
* Dropout: Default On
* Loss function: Default MSE
* The number of convolutional layers: Default 3
* Depth of each convolutional layers (individually designed): Default 16-32-64
* FC layer units (right after convolution part): Default 278
* Activation function for the convolution part: Default ReLU
* Convolution details: Default Same padding, Strides(1,1), Kernel initializer 'glorot_uniform'
* Pooling (on/off): Default On
* Pooling size: Default (2,2) max-pooling
* Kernel size for the convolution part: Default (3,3)
* The number of LSTM layers: Default 1
* LSTM units: Default 128
* Activation function for the LSTM part: Default tanh
* FC layer units (right after LSTM part): Default 1
* The number of FC layers (last part): Default 20
* (If the number of FC layers is two,) FC layer units (last layer): Default X