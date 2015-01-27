![](https://github.com/vikas-k-vijayakumar/AutonomousVehicle/blob/master/Images/SystemArchitecture.jpg)

The above figure displays the System Architecture. Following components would be a part of it:

- **Sensor Transmitter**: Captures sensory information from the vehicle and transmits it to the controller to make autonomous navigation possible

- **Sensor Receiver**: Receives transmitted sensory data and makes it available to the Neural Network as features
- **Neural Network**: Consists of two sub components
             - Training: Used only in Manual mode. Based on the supplied training data, tries to come up with appropriate weights / activations for the Neural Network  
             - Prediction: Used only in Auto mode. Based on the supplied feature set, tries to predict the output using the Neural Network
- **Control Transmitter**: Transmits the vehicle control commands to the vehicle
- **Control Receiver**: Receives the vehicle control commands from the transmitter and sends appropriate inputs to the propulsion system
- **Propulsion System**: Propels the vehicle