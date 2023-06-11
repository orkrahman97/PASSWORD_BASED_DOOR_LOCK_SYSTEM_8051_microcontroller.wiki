
# PASSWORD_BASED_DOOR_LOCK_SYSTEM Report

## Introduction:
The purpose of our project is to build a password-based door lock system using an 8051 microcontroller. Password base lock systems are very popular nowadays because of their simple yet very effective applications. Password-based systems are replacing a traditional key and lock-based system and password-based lock systems are also more secure and user-friendly than traditional Key-based systems.
## Tools:
* • Microcontroller 80C51
* • 2*16 LED Display
* • Keypad
* • Motor
* • Proteus Simulation Tool
* • Keil uv5
## Block Diagram:

![image](https://github.com/orkrahman97/PASSWORD_BASED_DOOR_LOCK_SYSTEM_8051_microcontroller/assets/67518144/7b5e8fd6-5040-46e3-b7f2-d5f20b59f0c3)

## Schematic Diagram:
![image](https://github.com/orkrahman97/PASSWORD_BASED_DOOR_LOCK_SYSTEM_8051_microcontroller/assets/67518144/65833c16-1298-4518-b274-32e154a8e14b)

## Work Procedures:
* • we have used MCU8051, A 2*16 LCD, A 4*3 keypad, and a motor to do this simulation.
* • We connected the LCD display with port 1 of MCU, Rows of the 4*3 keypad with port 2.0 to port 2.3, and the columns of 4*3 keypad with port 3.0 to port 3.2. Motor pins are connected with ports 3.3 and 3.4 of mcu8051. An internal oscillator that is inside the 8051 is used to give the clock cycle which will execute the instructions of the hex file. No power connection is needed as we are doing the simulation on proteus. This completes all the necessary connections between the devices to do the simulation.
* • After establishing all the connections with MCU and the other devices we wrote the c code in Keil uv5. This code contains all the instructions that will be given to MCU 8051 to run the simulation.
* • At the beginning of the code, we have included the reg51.h header file which includes all the library functions and necessary codes that is used to write code for Microcontroller 8051.
* • Then, we set all the connections of keypad, lcd and motor and the ports of MCU 8051 using the setb command. Then we declare one initialized array of 6 characters that holds the predefine pin “737271”. Then we declare another array of length 6 but it is uninitialized as it will be used to check the input password and predefined password later on.
* • Next, We define 6 functions named as Delay(), lcdCommand(), lcdData(), lcdDisplay(), keypadInput(), Passwordcheck(). lcdCommand function is used to give certain lcdCommand, lcdData function is used to pass data in the lcd, lcdDisplay is used to display strings as chatacter input and it has maximum 16 character displaying capability per line and only for 2 lines because we are using a 2*16 lcd. Delay function is used to create a delay in the code. The delay time unit is in millisecond (ms). KeypadInput() function is used to return the character input in the keypad and lastly Passwordcheck() function is used to match check whether the input password and predefined password is same or not. If the password is the same we display “Access granted” in line 1 and in line 2 we display “Door opened”. If passwords do not match we display “Access denied”. Lastly, we have the main function where we use the predefined lcdCommand function to turn the LCD on. Then we run an infinite loop and take user input and pass it into the uninitialized array of length 6. Finally, we call the passwordcheck() function to check whether the input password is correct or not.

## Project Environment:
To simulate the program circuit, we use the proteus simulation. All the code is written in embedded C code, which is not directly executed by the 8051 microcontrollers. To run the program first we need to build the program and convert the program in the hex file. The hex file is supported by the 8051 microcontrollers. It will run the simulation smoothly without any kind of errors.InShaAllah.
## Discussion:
While doing this project we got familiarized with the proteus simulation tool, Keil uv5 ide. We also learned how to use the LCD, keypad, and motors to build digital systems. We learned how to write c code for programming mcu8051 and how to generate hex file from the c code and how to use it with the proteus simulation file to run the simulation successfully. We faced difficulty when the motor that we used in the proteus simulation was not working. But after running proteus in admin mode the problem was resolved. The full project was done with the help of resources found online. We had no difficulties other than the motor not working. Everything else worked fine. It would have been better if we could do this project offline, on the university campus but due to covid we had no other option than to do the simulation online in proteus ad the lab was not held offline, We look forward to implementing it. this project offline if possible.
##  Advantages:
* 1. This project provides security
* 2. Power consumption is less
* 3. Used commonly available components
* 4. Project is simple and easy
## Applications:
This can be used by organizations to ensure authorized access to highly secured places.it is a simple circuit that can be used at residential places to ensure better safety. With a slight modification, this Project can be used to control the switching of loads through the password.

