# ModbusTcpIP Lib

This repository contains projects and libraries for Modbus TCP/IP communication, targeting STM32 microcontrollers and including a Visual Studio test application.

## Structure

- **Example Bluepill/**  
  Contains the `Bluepill_ModbusTCPIP` STM32CubeIDE project for the STM32F103C8T6 ("Bluepill") board.

- **NucleoF401RE_ModbuTCPIP/**  
  STM32CubeIDE project for the STM32F401RE Nucleo board.

- **lib/**  
  Shared libraries and code for Modbus TCP/IP functionality.

- **VisualStudioTester/ModdusTCP/**  
  C# Visual Studio project for testing Modbus TCP/IP communication on a PC.

- **.metadata/**  
  Eclipse/STM32CubeIDE workspace metadata (ignored by Git).

## Build Instructions

### STM32 Projects

Open the respective `.ioc` file in STM32CubeIDE and build using the IDE’s build commands.

### Visual Studio Project

Open `VisualStudioTester/ModdusTCP/ModdusTCP.sln` in Visual Studio and build the solution.

## Ignore Rules

See [.gitignore](.gitignore) for details on excluded files and folders (build outputs, IDE metadata, logs, etc.).

## License

MIT License

## Author

Vistx