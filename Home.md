### About
Two Arduino Unos wirelessly communicate via 2 RF24 transceivers. Both have push buttons and a different frequency is emitted for each button.  

### Description 
This project combines the Arduino Uno with a RF24 transceiver to wirelessly communicate with another Arduino Uno with a RF24 transceiver. Each Arduino has 3 buttons and a piezo speaker connected to it and whenever a button is pressed on the Arduino in the transmitter role, the other one in the receiver role should emit a tone from the speaker. The role is first determined by the A4 Analog pin in the Arduino. If the pin is grounded, the Arduino is set to the receiver role (role_led), but if the pin is set to 5V, the Arduino is set to the transmitter role (role_remote).

### Schematic x 2
![](https://github.com/gskidd/Arduino-RF24-Communication/blob/master/RFArduinoScem.png)