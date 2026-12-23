# Nova

Nova is an 8-bit computer which I am constructing to help me to fully understand how computers work and how various components interact. Both instructions and data are 8-bits in size and are used to perform a variety of functions.

Components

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

Commands

There are three categories of commands – MOVE, ALU and JMP.

First 2 bits

01 – MOVE

10 – ALU

11 – JMP

MOVE

MOVE commands are used to MOVE data between registers, RAM and the 8-bit input.

Bits

00 – Register → Register

01 – Input → Register

10 – RAM → Register

11 – Register → RAM

Register to Register

For example, ‘01000100’ copies data from register R0 to register R1 (data remains in R0).

Input to Register

For example, ‘01010100’ takes an 8-bit value which we input (as Byte 2) and places it into register R1.

RAM to Register

For example, ‘01100100’ reads data from RAM (the address of which is identified by the following byte) and places it into register R1.

Register to RAM

For example, ‘01110001’ stores data from register R1 into RAM (the address of which is identified by the following byte).

ALU

As mentioned above, the first two bits identify these commands – they are ‘10’. The following three bits identify which function is to be carried out.

Bits

111 – ADD

110 – SUB

101 – AND

100 – XOR

011 – Left Shift

010 – Right Shift

The dedicated ALU register acts as the first operand and a chosen general purpose register acts as the second operand. The output of the function is then placed back in the dedicated ALU register.

For example, ‘10111001’ causes:

R0 = R0 + R1

JMP

Again the first two bits identify these commands – they are ‘11’. The following four bits identify which type of jump is to occur.

Bits

0000 – Direct

0001 – Zero

0010 – Not zero

0011 – Negative

0100 – Not negative

0101 – Carry/overflow

0111 – R0 > specified register

1000 – R0 < specified register

1001 – CALL

1010 – RET

Direct

Alters the Program Counter to point to a specific address (identified by the following byte).

Conditional

Examines one or more flags or compares data to determine whether or not to make a jump.

CALL

Transfers control to another section of a program.

RET

Returns from a CALL.
