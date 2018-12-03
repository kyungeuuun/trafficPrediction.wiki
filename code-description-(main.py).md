## Parameters
### Task parameters (decided for each task)
* Forecasting horizon: Predict speed after ~ hours ([1, 3, 6, 12])
* Sequence length: Predict using ~ sequences ([6, 12, 24])
* Image size: (Spatial information) Predict using neighbor links within ~ km radius. ([0.2, 0.5, 1, 2, 5])
  * **확인 바람** *integer로 형 변환해서 쓰던데, float 범위의 값을 넣어도 되나요?* 
* **확인 바람** Image depth: *input_depth로 전달하는 값이던데 0 외 무슨 값이 들어가나요?*
* Model: DNN algorithm. ([LSTM, CNNLSTM, 2d-LSTM, 3d-CNN] + (temp models))
  * **확인 바람** : *temp models 이게 의미하는 바는?*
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
  * *해당 변수 normalization_opt의 type과 value 가 불 명확 (string or integer?)*
* Trajectory/Coordinates: All (Known coordinates are connected by linear interpolation.)

### Should be tuned (go HPO!); Related with DNN architecture

* LSTM: Input - LSTM - Activation(LSTM) - FC - Output(units=1)
* CNN-LSTM: Input - CNN(Conv1-Pooling-Act-Batchnorm-Conv2-Act-Batchnorm-Conv3-Act-Batchnorm) - Flatten - FC - LSTM - Act(LSTM) - FC - Output(units=1)

* Batch size: Default 64
 * **범위 확인필요**
* Max epoch: Default 30
 * **범위 확인필요**
* Optimizer: Default Adam
 * **범위 확인필요**
* Learning rate: Default 1e-04
 * **범위 확인필요**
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
  * **범위 확인필요**
* Kernel size for the convolution part: Default (3,3)
  * **범위 확인필요**
* The number of LSTM layers: Default 1
  * **범위 확인필요**
* LSTM units: Default 128
  * **범위 확인필요**
* Activation function for the LSTM part: Default tanh
  * **범위 확인필요**
* FC layer units (right after LSTM part): Default 1
  * **범위 확인필요**
* The number of FC layers (last part): Default 20
  * **범위 확인필요**
* (If the number of FC layers is two,) FC layer units (last layer): Default X
  * *무슨 뜻인지???*