# Nova

Nova is an 8-bit computer which I am constructing to help me to fully understand how computers work and how various components interact. Both instructions and data are 8-bits in size and are used to perform a variety of functions.

## Components

8-bit ALU – carries out mathematical and logic functions.

3 General Registers – for holding data.

1 ALU register – used as the first operand for ALU functions.

64 bytes of RAM – for storing and retrieving data.

256 bytes of instruction storage – for holding programs.

8-bit input – to allow us to input an 8-bit data value.

Control Unit – interprets instructions and co-ordinates activity.

Program Counter – identifies which instruction will be executed next.

Instruction Register – contains the current instruction.

Flags – contain details regarding the outcome of functions.

## Circuits

Some of the transistor circuits implemented in Nova are shown below. I am constructing both AND and XOR gates from transistors and then using these to construct further logic gates. Other logic gates have been previously defined and their JSON definitions also provided within a digital simulation environment.

### Full Adder
![Full Adder](Images/FULL-adder-circuit-design.png)

### NAND Gate
![NAND Gate](Images/NAND-logic-gate_circuit.png)

### OR Gate
![OR Gate](Images/OR-logic-gate_Circuit.png)

### XOR Gate
![XOR Gate](Images/Xor-logic-gate_circuit.png)

## Fibonacci Sequence Demo

I have also added a video showing Nova working. In the video, the 8-bit computer calculates the Fibonacci sequence and displays the results.

I have included the program code used to calculate the Fibonacci sequence in the `Code` folder as a text document.
Video: https://youtu.be/JVFSilWti3U?si=qZLIg8ORmZJEzDLw

## Nova Docs![Nova Docs](Docs.md)

I have also produced a new file called ‘docs.md’ which describes both the structure and constituent parts of Nova – and how they are combined to produce the 8-bit computer.

## How to use Nova

As mentioned earlier, Nova has been created using a programme called Digital Logic Sim (developed by Sebastian Lague).
Software

### Digital Logic Sim
https://sebastian.itch.io/digital-logic-sim
To execute Nova on Windows:
Download and install Digital Logic Sim.
Download (or clone) this project.
Open a window by pressing the keys ‘Win + R’ and type in %USERPROFILE%\AppData\LocalLow.
Within this directory open the ‘SebastianLague’ folder.
Then open the ‘Digital Logic Sim’ folder.
Next open the ‘V1’ folder and then the ‘Projects’ sub-folder.
Copy the Nova project folder (from this project) into the Projects folder.
Finally, open Digital Logic Sim and open the Nova project.

As mentioned, the repository also provides the JSON files for various circuits and parts which are used to construct Nova.

## Past Project :
I have made a 8 bit ALU already.
https://github.com/Md-Althaf/8-Bit-ALU

### Reviewer Notes: 
Don't need to make schematics for the whole Circuit 
as all the schematics is already there in the simulation in 'And' , 'OR' , Not , so I already attach schematic for the These logic gates so everything is made of these logic gates so 
now it's just like solving a puzzle . 
