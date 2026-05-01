# ROOT Build & Installation Script (macOS)

This repository provides a simple automation script to download, compile, and install ROOT (CERN data analysis framework) from source on macOS.

## Overview

The script automates the full installation workflow:

- Downloads the specified ROOT source tarball from the official CERN repository  
- Extracts the source files  
- Configures the build using `cmake`  
- Compiles the source using `make`  
- Installs ROOT into a user-defined directory  

It enables clean, version-specific installations where each ROOT version is isolated.

---

## Tested Environment

This script has been tested with the following configuration:

- **Operating System:** macOS Tahoe  
- **Compiler Toolchain:** Apple Clang (via Xcode 26.4)  
- **C++ Standard:** C++17  
- **Shell:** `zsh`  
- **Build System:** `cmake` + `make`  

It should work on similar macOS systems with minimal adjustments.

---

## Directory Structure

For a given version `<VER>`, the script creates the final installation path:
~/softwares/ROOT/<VER>/install

---

## Prerequisites

Ensure the following are installed before running the script:

### Xcode Command Line Tools
```bash
xcode-select --install
brew install cmake wget
```

## Usage

Step 1: Make the Script Executable

```bash
chmod +x compile

```
Step 2: Run the Script. Provide the desired ROOT version as an argument:
```bash
./compile 6.36.04

```
