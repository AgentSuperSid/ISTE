# Project Documentation for Ghidra

**Name:** Siddhanth Shetty  
**Official repository:** https://github.com/NationalSecurityAgency/ghidra

## Project Overview

### What does the tool do?

Ghidra is an open-source software reverse engineering tool used to analyze compiled programs. It can **disassemble** machine code into assembly instructions and **decompile** it into more readable C-like pseudocode. The pseudocode helps users understand the program, but it may not be identical to the original source code.

### What problems does it solve?

Ghidra helps analysts understand how a program works when its original source code is unavailable. It also helps with:

- **Scalability:** It provides tools and automation to help analysts handle complex programs with a large number of functions.
- **Teaming:** It supports collaboration between multiple analysts, allowing them to share information and work on a project together.
- **Customization and extensibility:** Users can write their own scripts to automate tasks and create extensions that add features based on their needs.

### Who typically uses it?

Malware analysts, security researchers, reverse engineers, and students can use Ghidra to understand how compiled software works, investigate suspicious programs, and study possible security vulnerabilities.

## Repo Structure

## Technologies Used
- Java(Primary) - Used for building much of the software
- C++ - Used in native components(code complied directly for our CPU/OS) including the decompiler.
- HTML - Just for documentations, links for training materials
- Shell - Used for writing automation scripts for operating system tasks like launching Ghidra on Linux or MacOS.
- Python - For scripting and automation of analysis tasks.PyGhidra(Python library for Ghidra) also allows Python code to access Ghidra's features.
- Gradle - A build tool to automate tasks like preparing dependancies from it source code to your system.
- Sleigh - Used to describe processor instructions and their behavior, which helps Ghidra  analyze programs for different processor architectures.
