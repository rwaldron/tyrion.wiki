##Payload Messages##
Payload messages come in a | delimited array and each element in the array is a separate command.

Each command is a comma delimited array with the first element being the command type. Valid command types for Payload are:

* 0x76 (118): I2C_REQUEST
* 0x78 (120): I2C_CONFIG
* 0x7A (122): SAMPLING_INTERVAL
* 0x90 (144): DIGITAL_WRITE
* 0xE0 (224): ANALOG_WRITE
* 0xE1 (225): SERVO_WRITE
* 0xF4 (244): PIN_MODE
* 0xFF (255): SYSTEM_RESET

####I2C_REQUEST####
* command[0]: 118
* command[1]: 7-bit I2C Address 
* command[2+]: Bytes to write

####I2C_CONFIG####
* command[0]: 120
* command[1]: Data pin
* command[2]: Clock pin

####SAMPLING_INTERVAL####
* command[0]: 122
* command[1]: Sampling interval in milliseconds

####DIGITAL_WRITE####
* command[0]: 144
* command[1]: Pin
* command[2]: Least significant byte
* command[3]: Most significant byte

####ANALOG_WRITE####
* command[0]: 224
* command[1]: Pin
* command[2]: Least significant byte
* command[3]: Most significant byte

####SERVO_WRITE####
* command[0]: 225
* command[1]: Pin
* command[2]: Least significant byte
* command[3]: Most significant byte

####PIN_MODE####
* command[0]: 244
* command[1]: Pin
* command[2]: Mode (0 - 4)

####SYSTEM_RESET####
* command[0]: 255

##Report Messages##

Report messages come in a | delimited array and each element in the array is a separate command.

Each command is a comma delimited array with the first element being the command type. Valid command types for Report are:

* 0x76 (118): I2C_REQUEST
* 0xC0 (192): REPORT_ANALOG
* 0xD0 (208): REPORT_DIGITAL

####I2C_REQUEST####
* command[0]: 118
* command[1]: 7-bit I2C Address 
* command[2]: Subcommand
* command[3]: Register
* command[4]: Length

####REPORT_ANALOG####
* command[0]: 192
* command[1]: pin

####REPORT_DIGITAL####
* command[0]: 208
* command[1]: pin
