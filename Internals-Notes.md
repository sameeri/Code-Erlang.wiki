### About

Understanding the underlying mechanisms and how things work is one of my interest areas. This is because i believe it is essential for me to understand the system that i code for.

### BEAM VM

* BEAM => Bogdan/Björn Erlang Abstract Machine
* The BEAM virtual machine is a register based VM.
* A register based VM means that arguments are passed via the registers, not the stack.
* If a function is recursively called, the registers are over-written. In such cases the stack is used.
* Each process has its own set of registers.


### Instruction set
* The BEAM VM has about 158 instructions in its instruction set.
* We can dump an assembly of an Erlang program, say hello.erl using the command `erlc -S hello.erl`.
* Every instruction has 0 or more arguments.
* The arguments are usually encoded to make it compact.

