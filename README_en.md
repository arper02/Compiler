# Yet another C-like language (YACLL)

## Task description

The task was to develop a platform for translation ad execution of a high-level source code.
To complete the task I needed to implement all stages of translation.

## Stages of translation

Compiler development consists of several analyzers:
* Lexicial alanyzer
* Syntax analyzer
* Semantics analyzer
* Optimizer
* Code generation

## Assembler

Right after the compiler generated from original source code an assembler code we need to generate bytecode for virtual processor.

## Program executiom

To execute bytecode I developed a simple virtual machine which emulates a real CPU.
Virtual machine has ***RAM***, a set of ***registers***, ***flags*** and a ***stack***.

## Results

The project involved writing ~5 KLOC lines of C++ code.
