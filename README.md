# Menu-Driven Calculator Using C

**Course:** 26GE005 – Problem Solving Using C  
**College:** Bannari Amman Institute of Technology, Sathyamangalam  
**Department:** Computer Science and Engineering  
**Team:** 2  
**Faculty:** Ammu V  
**Academic year:** 2026–27, Semester I

## Project description

This mini project is a menu-driven calculator written in C. It performs four basic arithmetic operations on two numbers: addition, subtraction, multiplication and division. The menu repeats until the user selects Exit. The program checks division by zero and displays a message for invalid menu choices.

## Team members

| Name | Register number |
|---|---|
| Sreenithi B | 7376261CS409 |
| Shivani S | 7376261CS397 |
| Shruthi S | 7376261CS402 |

## Concepts used

- Variables and data types (`int`, `float`)
- Input and output (`scanf`, `printf`)
- Arithmetic operators (`+`, `-`, `*`, `/`)
- `switch` statement
- `if-else` decision making
- `do-while` loop

## Files

- `menu_calculator.c` – C source code
- `sample_output.txt` – example program output
- `Team_Menu_Driven_Calculator_Report.pdf` – project report supplied for this project

## How to compile and run

### GCC

```bash
gcc menu_calculator.c -o menu_calculator
./menu_calculator
```

### Windows (MinGW)

```bash
gcc menu_calculator.c -o menu_calculator.exe
menu_calculator.exe
```

You can also open `menu_calculator.c` in Code::Blocks, build it, and run it.

## Sample test cases

| Operation | Input | Expected result |
|---|---|---|
| Addition | Choice 1; 12 and 8 | 20.00 |
| Subtraction | Choice 2; 15 and 6 | 9.00 |
| Multiplication | Choice 3; 7 and 5 | 35.00 |
| Division | Choice 4; 20 and 4 | 5.00 |
| Division by zero | Choice 4; 10 and 0 | Error message |
| Invalid option | Choice 9 | Invalid choice message |
| Exit | Choice 5 | Thank-you message and program ends |

## Note

Before submission, confirm the project title and team details with your course faculty. Add screenshots of your own program running to this repository, as required by the mini-project guidelines.
