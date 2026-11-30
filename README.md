# OS Lab 5 - Process Management, Linker and Loader

## Description
Solutions for Assignment 2 (CSE233 - Operating Systems, Alamein International University).
The project has small C programs about creating processes with `fork()`, and about the roles of the linker and the loader.

## Files
| File | Purpose |
|------|---------|
| `process_creation.c` | Creates a child process using `fork()` |
| `file1.c`, `file2.c` | Two files linked together into one program |
| `simple_program.c` | Simple program used to inspect libraries with `ldd` |
| `Makefile` | Builds all the programs |
| `answers.txt` | Explanations and theory answers |
| `LICENSE` | MIT License |

## Requirements
- Linux
- GCC (`sudo apt install gcc`)
- make (`sudo apt install make`)

## Installation
```bash
git clone <your-repo-link>
cd os-lab5
```

## Usage
Build everything:
```bash
make
```
Run the programs:
```bash
./process_creation
./output_program
./simple_program
ldd simple_program
```
Clean the build files:
```bash
make clean
```

## Author
Reem Waleed - ID: 24100551

## License
This project is licensed under the MIT License. See the [LICENSE](LICENSE) file.
