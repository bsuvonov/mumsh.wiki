# Project Documentation for Mumsh

---

## Table of Contents
1. [Project Overview](#1-project-overview)
2. [System Requirements](#2-system-requirements)
3. [Installation and Build](#3-installation-and-build)
4. [Core Components](#4-core-components)
   - [Main Loop](#main-loop)
   - [Command Parsing](#command-parsing)
   - [Command Execution](#command-execution)
   - [Signal Handling](#signal-handling)
   - [Built-in Commands](#built-in-commands)
5. [Handling Redirection and Pipelining](#5-handling-redirection-and-pipelining)
6. [Error Handling](#6-error-handling)
7. [Testing](#7-testing)
8. [Contributing](#9-contributing)

---

## 1. Project Overview

The **Mumsh Shell** is a basic command-line shell built using C, designed to provide essential features found in standard Unix shells such as `bash` and `sh`. The shell supports features like:

1. **Command Execution**: Supports simple commands like `ls`, `cat`, and `echo`.
2. **Input/Output Redirection**: Supports redirecting input and output using symbols such as `>` and `<`.
3. **Pipelining**: Allows chaining multiple commands with `|`, connecting the output of one command to the input of another.
4. **Built-in Commands**: Includes support for basic shell commands like:
   - `cd`: Change directory
   - `pwd`: Print current working directory
5. **Signal Handling**: Gracefully handles interrupts such as `Ctrl-C` without terminating the shell unexpectedly.
6. **Handling Quotes in Commands**: The shell supports single (`'`) and double (`"`) quotes.

---

## 2. System Requirements

- **Operating System**: Linux (Ubuntu recommended)
- **Compiler**: GCC or Clang
- **Development Tools**: Makefile for building the project, `clang-tidy` for code analysis

---

## 3. Installation and Build

### Prerequisites:
Ensure that you have the necessary development tools installed:

```bash
sudo apt update
sudo apt install clang make gcc
```

### Build Instructions:
1. Clone the repository
```bash
git clone ssh://git@focs.ji.sjtu.edu.cn:2222/ece482-24fa/SuvonovBunyod522370990020-p1.git
```
2. Navigate to the project directory and build the shell. You can use the Makefile:
```bash
cd SuvonovBunyod522370990020-p1
make
```
This will generate two executables: mumsh and mumsh_memory_check.

3. Run the shell:
```bash
./mumsh
```

## 4. Core Components

**Main Loop (`main.c`)**

The main loop is the entry point of the shell. It:
- Displays the shell prompt (`mumsh $ `).
- Reads user input.
- Parses and executes the commands.

This loop continues until the user inputs the `exit` command or presses `CTRL-D` in an empty line.

**Command Parsing (`parser.c`)**

The parser splits user input into tokens, identifies commands, and handles redirection (`>`, `<`, `>>`) and pipes (`|`). It manages the input structure, which is then passed to the executor for processing.

**Command Execution (`executor.c`)**

This module is responsible for running commands using `fork()`, `execvp()`, and `wait()`. It also manages redirection and pipes through the use of system calls like `dup2()`.

**Signal Handling (`signal_handler.c`)**

This component manages interrupts like `SIGINT` (Ctrl-C) to prevent the shell from crashing unexpectedly. It ensures that processes are managed correctly when interrupted.

**Built-in Commands (`built_in.c`)**

Certain commands are handled internally, without forking new processes. The supported built-in commands are:
- `cd`: Changes the current directory.
- `pwd`: Prints the current working directory.

---

## 5. Handling Redirection and Pipelining

### Redirection
The shell supports input and output redirection:
- **Input Redirection** (`<`): Reads input from a file.
- **Output Redirection** (`>`): Writes output to a file.
- **Append Output** (`>>`): Appends output to a file.

The implementation uses `dup2()` to redirect file descriptors, ensuring the correct files are read from or written to.

### Pipelining
The shell allows piping multiple commands with `|`. Each command in the pipeline runs concurrently in separate processes. Pipes are implemented using the `pipe()` system call, which connects the output of one process to the input of another.

Example of handling a pipeline:
```c
pipe(pipe_fd);
pid_t pid = fork();
if (pid == 0) {
    dup2(pipe_fd[1], STDOUT_FILENO); // Redirect stdout to pipe
    close(pipe_fd[0]);
    execvp(...);
}
```

## 6. Error Handling

Error handling is crucial for the Mumsh shell. The following errors are handled:

- **Command not found**: Displays an error message if the command cannot be executed.
- **File not found**: Displays a "No such file or directory" error for invalid files used in redirection.
- **Permission denied**: If the shell cannot access a file for writing or reading, it displays an appropriate error message.
- **Syntax errors**: Detects and reports invalid command syntax, such as duplicate redirections or missing commands. For example, a command like `cat < file < file2` will return an error.


## 7. Testing

Testing is important to ensure that the shell behaves correctly under various conditions. You can test the shell manually by running a variety of commands with different combinations of redirection, piping, and built-in commands. Automated testing scripts can also be used by giving input through STDIN and analyzing the result printed to STDOUT of the program. 

The program is tested by school's online judge and got full scores for all testcases.

## 8. Contributing

You are welcome to fork the repo, change/add code, and make a PR if you are interested in contributing