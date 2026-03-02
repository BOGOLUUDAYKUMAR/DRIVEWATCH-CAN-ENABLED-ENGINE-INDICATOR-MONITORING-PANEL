Overview:
DRIVEWATCH is a CAN-based engine monitoring panel developed using Embedded C. 
The system receives real-time CAN messages from the vehicle Electronic Control Unit (ECU) and monitors engine indicator status, fuel level, and engine temperature. 
It simulates a vehicle dashboard for real-time parameter monitoring and diagnostics.

Features:
Controller Area Network (CAN) communication
Real-time engine indicator monitoring
Fuel level monitoring
Engine temperature monitoring
LCD and LED-based visual indication
CAN message ID and data byte parsing

Technologies Used:
Embedded C
Controller Area Network (CAN) Protocol
Microcontroller (LPC21xx / relevant microcontroller)
LCD Interface
LED Indicators
DB18B20 (Temp Sensing)
UART for debugging

Working Principle:
The microcontroller receives CAN frames from the Electronic Control Unit (ECU).
The received message ID is verified.
Required data bytes such as fuel level, temperature, and indicator status are extracted.
Corresponding indicators are activated, and parameter values are displayed on the LCD.

Applications:
Automotive dashboard systems
Vehicle diagnostics systems
Real-time engine parameter monitoring
