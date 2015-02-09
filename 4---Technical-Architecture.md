## 4.1 Technical Components

![](https://github.com/vikas-k-vijayakumar/AutonomousVehicle/blob/master/Images/TechnicalArchitecture-Components.jpg)

The above figure displays the various technical components which play the various roles defined for the system.

- **Android Device**: Runs the android application
- **Android Application**: Makes use of the android device camera to capture videos and relays this information to the Sensor Receiver.

- **Java Desktop Application**: Consists of the following sub components
  - **SWT Module**: By primarily making use of SWT tool kit, Provide the GUI which will
    - Accept parameters from the user for the Sensor Transmitter and connect to it
    - Accept parameter from the user for Arduino micro controller component in Control Transmitter
    - Display the video transmitted by the Sensor
    - Display the application log
    - When in manual mode, accept navigation action input from user. Along with the frame/image data, this information is persisted on the disk to be used as training data for the neural network 
    - When in auto mode, display the navigation action predicted by the neural network
    - Provide means to the user to review any captured training files for the frame/image and its corresponding navigation action
   - **RXTX Module**: By making use of RXTX libraries, send the navigation action from the Java Desktop Application to the Arduino micro controller component in Control Transmitter
  - **Apache Commons Math Module**: By primarily making use of Apache Commons Math libraries, predict the navigation action. The module would take the frame/image data as input along with the weights/activations for the neural network and predict the navigation action as an output. It is used in Auto mode.

- **Octave Application**: make use of the training files captured by the Java Desktop Application to train one or more Neural Networks and come up with the best solution. Use only during the manual mode i.e during training

- **Arduino micro controller (Control Transmitter)**: Receives navigation action input from the Control Transmitter and forwards it to the XBee Radio Module (Router) using the TX pin on Arduino.

- **XBee Radio Module (Control Transmitter)**: Receives navigation action input from the Arduino micro controller component of Control Transmitter and transmits it over radio frequency to the XBee Radio Module (Controller) which is logically a part of the Control Receiver. Configured as a XBee Router in AT mode.

- **XBee Radio Module (Control Receiver)**: Receives navigation action input from the XBee Radio Module component of Control Transmitter over radio frequency and forwards it to the Arduino micro controller component of the Control Receiver using the RX pin on Arduino. Configured as a XBee Controller in AT mode.

- **Arduino micro controller (Control Receiver)**: Receives navigation action input from the XBee Radio module component of Control Receiver on its RX pin and transmits the appropriate electrical signals to the propulsion system. The possible navigation actions are
  - **0**: Move forward by one unit.
  - **1**: Move backward by one unit, _currently not supported_
  - **2**: Turn right and move forward by one unit
  - **3**: Turn left and move forward by one unit
  
- **Propulsion System**: Propels the vehicle based on the signals received from the Arduino micro controller component of the Control Receiver. Has mainly the following components
  - **L293D Dual H-Bridge**: An electronic circuit which enables a voltage to be applied across a load in either direction, they allow the DC motors to run either forward or backward
  - **Rear DC Motor**: Propels the vehicle forward when running forward and backward when running backward
  - **Front DC Motor** Turns the vehicle to the right when running forward and to the left when running backward, made possible because of mechanical components.


## 4.2 Component Interactions

![](https://github.com/vikas-k-vijayakumar/AutonomousVehicle/blob/master/Images/TechnicalArchitecture-Interactions.jpg)

The above figure displays the interaction mechanisms between the various technical components

| From | To | Interaction Mechanism | Data Format
| :--- | :--- | :--- | :--- |
| Android Device | Java Desktop Application |  TCP Packets transmitted over WIFI network to which both the Android device and Desktop are connected | Primitive data formats. The following information will be written into the data stream sequentially and can be considered as a single Sensor Data Packet: FrameWidth (Integer), FrameHeight (Integer), PixelDepth (Integer), PixelArray (Byte Array, contains FrameWidth * FrameHeight grayscale values for the frame/image) |
| Java Desktop Application (SWT) | Java Desktop Application (Apache Commons Math)| Intra-Process communication using Java Blocking Queue | ToDo |
| Java Desktop Application (SWT) | Java Desktop Application (RXTX) | Intra-Process communication using Java Blocking Queue | Instances of object of type 'ControlMessage'. the only available object property is 'steeringDirection' |
| Java Desktop Application | Octave Application | File based, Java Desktop Application creates the training file. This is then processed by the Octave application when required | File has CSV format. Each pixel in the frame transmitted by the sensor is represented by one column and has its grayscale value. he last column is the SteeringDirection or Navigational command supplied by the human |
| Java Desktop Application (RXTX) | Control Transmitter (Arduino) | Serial communication using RXTX libraries | - |
| Control Transmitter (Arduino) | Control Transmitter (XBee - Router) | Serial communication from TX pin of Arduino to 'Data In' pin of XBee | - |
| Control Transmitter (XBee - Router) | Control Receiver (XBee - Coordinator) | Radio frequency signals using ZigBee protocol | Primitive data type representing SteeringDirection transmitted over radio frequency |
| Control Receiver (XBee - Coordinator) | Control Receiver (Arduino) | Serial communication from 'Data Out' pin of XBee to RX pin of Arduino | - |
| Control Receiver (Arduino) | Propulsion System | Electrical signals | - |