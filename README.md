# C++ Mastery

My journey learning modern C++ through [LearnCpp](https://www.learncpp.com/),
hands-on exercises, debugging challenges, and independent projects.

## Goals

- Develop a strong understanding of modern C++.
- Understand memory management and object lifetimes.
- Write efficient, readable, and maintainable code.
- Master object-oriented programming and the STL.
- Develop practical debugging and problem-solving skills.
- Apply C++ to systems and embedded software development.

## Development Environment

| Tool | Technology |
|------|------------|
| Language | C++23 |
| Operating System | Ubuntu 26.04 (WSL2) |
| Compiler | GCC 15.2 |
| Debugger | GDB 17.1 |
| Editor | Visual Studio Code |
| Version Control | Git and GitHub |

## Learning Progress

| Chapter | Topic | Status |
|---------|-------|--------|
| 0 | [Introduction and Getting Started](./chapter_00_getting_started/) | 🟡 In Progress |
| 1 | [C++ Basics](./chapter_01_basics/) | ⚪ Not Started |
| 2 | [Functions and Files](./chapter_02_functions_and_files/) | ⚪ Not Started |

## Repository Organization

Each chapter contains three components:

- **lessons/** — Code examples and experiments.
- **exercises/** — Practice problems and solutions.
- **notes.md** — Key concepts, mistakes, and takeaways.

Independent projects are stored in the `projects/` directory.

## Building and Running

### Prerequisites

```bash
sudo apt update
sudo apt install build-essential gdb
```

### Manual Compilation

```bash
mkdir -p build

g++ -std=c++23 -Wall -Weffc++ -Wextra -Wconversion \
    -Wsign-conversion -pedantic-errors -g -O0 \
    chapter_00_getting_started/lessons/hello_world.cpp \
    -o build/hello_world
```

```bash
./build/hello_world
```

### VS Code Shortcuts

| Shortcut | Action |
|----------|--------|
| Ctrl + Shift + B | Compile |
| Ctrl + F5 | Compile and run |
| F5 | Start debugging |
| F9 | Toggle breakpoint |
| F10 | Step over |
| F11 | Step into |

The included VS Code configuration supports single-file C++ programs
using the Microsoft C/C++ extension in WSL.

## Resources

- [LearnCpp](https://www.learncpp.com/)
- [C++ Reference](https://en.cppreference.com/)
- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)