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

- **Java (primary):** Used to build much of the Ghidra application.
- **C++:** Used in native components, including the decompiler.
  Native code is compiled for a target operating system and processor.
- **HTML:** Used for documentation, help pages and training materials.
(Ghidra is primarily a desktop application. Its GitHub repository
can be viewed in a browser.)
- **Shell:** Used for scripts that automate operating system tasks,
  such as launching Ghidra on Linux or macOS.
- **Python:** Used for scripting and automating analysis tasks.
  PyGhidra, a Python library for Ghidra, also allows Python code to
  access Ghidra's features.
- **Gradle:** A build tool used to automate tasks such as preparing
  dependencies and building Ghidra from its source code.
- **Sleigh:** A language used to describe processor instructions and
  their behavior, helping Ghidra analyze programs for different
  processor architectures.

**Source:** [Ghidra Developer's Guide](https://github.com/NationalSecurityAgency/ghidra/blob/master/DevGuide.md)

