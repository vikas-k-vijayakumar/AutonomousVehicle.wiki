![](https://github.com/vikas-k-vijayakumar/AutonomousVehicle/blob/master/Images/TechnicalArchitecture-Components.jpg)

The above figure displays the various technical components which play the various roles defined for the system.

- **Android Device**: Runs the android application
- **Android Application**: Makes use of the android device camera to capture videos and relays this information to the Sensor Receiver.

- **Java Desktop Application**: Consists of the following sub components
  - **SWT Module**: Provide the GUI which will
    - Accept parameters from the user for the Sensor Transmitter and connect to it
    - Accept parameter from the user for arduino micro controller component in Control Transmitter
    - Display the video transmitted by the Sensor
    - Display the application log
    - When in manual mode, accept navigation input from user. Along with the frame/image data, this information is persisted on the disk to be used as training data for the neural network
    - When in auto mode, display the navigation action predicted by the neural network
    - Provide means to the user to review any captured training files for the frame/image and its corresponding navigation action
 