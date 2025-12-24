# Development Environment
The project is developed on a Linux host, which provides a slight advantage in tool availability.

- Compiler: GCC (configured as a cross-compiler to avoid host runtime file linking).
- Assembler: NASM (chosen for its preferred syntax).
- Build System: GNU Make for build automation.
- Emulator: Bochs (IA-32) for its specialized debugging features and log output.

# Building and Running
Warning: It is highly recommended to run this project in a virtual machine or emulator.

1. Install Dependencies:
   sudo apt-get install build-essential nasm genisoimage bochs bochs-sdl

2. Compile and Build ISO:
   make os.iso

3. Run in Bochs:
   make run
