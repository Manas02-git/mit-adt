
## Experiment Index

| No. | Unit | Experiment | File |
|---|---|---|---|
| 1 | I | Basic I/O with int, float, double, char, string | `exp01_basic_io.c` |
| 2 | I | Area of a circle | `exp02_circle_area.c` |
| 3 | I | Average of three numbers | `exp03_average.c` |
| 4 | I | Swap two numbers using a temporary variable | `exp04_swap_temp.c` |
| 5 | I | Single-line and multi-line comments | `exp05_comments.c` |
| 6 | II | Operator precedence and associativity | `exp06_precedence.c` |
| 7 | II | Even or odd | `exp07_even_odd.c` |
| 8 | II | Positive, negative or zero | `exp08_pos_neg_zero.c` |
| 9 | II | Menu-driven calculator (switch-case + do-while) | `exp09_calculator.c` |
| 10 | II | Multiplication table with while, do-while and for | `exp10_table.c` |
| 11 | III | Array values and memory addresses | `exp11_array_address.c` |
| 12 | III | Sum of 1-D array elements | `exp12_array_sum.c` |
| 13 | III | Matrix addition (2-D array) | `exp13_matrix_add.c` |
| 14 | III | Factorial using a user-defined function | `exp14_factorial.c` |
| 15 | III | Triangle area with four function types | `exp15_function_types.c` |
| 16 | IV | Student record using a structure | `exp16_structure.c` |
| 17 | IV | Union and shared memory | `exp17_union.c` |
| 18 | IV | N employees using an array of structures | `exp18_struct_array.c` |
| 19 | IV | String length and reverse without built-ins | `exp19_string_manual.c` |
| 20 | IV | String operations using `string.h` | `exp20_string_builtin.c` |
| 21 | V | Pointer basics | `exp21_pointer.c` |
| 22 | V | Double pointer | `exp22_double_pointer.c` |
| 23 | V | Swap using call by reference | `exp23_call_by_reference.c` |
| 24 | V | Create a file and store/read student data | `exp24_file_student.c` |
| 25 | V | Count lines in a text file | `exp25_count_lines.c` |

## How to Compile and Run

```bash
gcc exp01_basic_io.c -o exp01
./exp01          # Linux / macOS
exp01.exe        # Windows
```

Add `-Wall -Wextra` to see warnings. Experiments that use `math.h` need `-lm`.

## Key Concepts Covered

- **Compilation stages:** preprocessing, compilation, assembly, linking, execution.
- **Format specifiers:** `%d` int, `%f` float, `%lf` double, `%c` char, `%s` string. A mismatch causes undefined behaviour.
- **Control flow:** if / else-if ladder, switch-case, `break`, `continue`, and the while, do-while and for loops.
- **Modularity:** the four function types (arguments or not, return value or not), call by value and call by reference.
- **Data organisation:** structures, unions, arrays of structures, and strings as `\0`-terminated char arrays.
- **Memory and files:** pointers, double pointers, `fopen`, `fprintf`, `fscanf`, `fgetc` and `fclose`.

## Important Points and Insights

1. **Integer division truncates.** In Exp 3, `float` variables are used so `(a+b+c)/3` keeps its decimals.
2. **Use a space before `%c`** in `scanf(" %c", &ch)`. It skips the leftover newline in the input buffer (Exp 1, 11).
3. **`scanf("%s")` stops at whitespace.** It can't read "John Smith", and it has no bounds check, so long input overflows the buffer. Use `fgets()` or `scanf("%49s", name)` for safer input.
4. **Arrays need no `&` with `%s`.** The array name decays to a pointer.
5. **Precedence:** `a + b * c` gives 25, while `(a + b) * c` gives 30 (Exp 6). Use parentheses when in doubt.
6. **`do-while` runs at least once.** That makes it a good fit for menu-driven programs (Exp 9). Guard against division by zero.
7. **Array elements are contiguous.** Addresses differ by `sizeof(type)`: 4 bytes for int and float, 1 byte for char (Exp 11). Addresses change on every run.
8. **Union size equals its largest member** (Exp 17). Writing one member overwrites the others, so the "corrupted" values depend on the compiler and system.
9. **Factorial overflow.** `long` is 32-bit on Windows and overflows after 12!. On 64-bit Linux it overflows after 20!. Use `unsigned long long` for larger values (Exp 14).
10. **Exp 15 caveat.** The no-argument functions rely on global variables. Function (c) only gives a meaningful result because function (a) set the globals first.
11. **`strrev()` is non-standard.** It works on Turbo C and some MinGW builds, but not on GCC/Linux. Exp 20 uses a manual reverse loop that works everywhere.
12. **`strcat` needs room.** The destination array must be large enough to hold both strings.
13. **Check `fopen()` for `NULL`** before reading or writing (Exp 24, 25).
14. **Use `int`, not `char`, for `fgetc()`.** `EOF` is an `int`, and a `char` variable can break the comparison on some platforms (Exp 25). A last line with no trailing `\n` isn't counted.
15. **Swapping needs pointers.** Call by value only changes local copies, so Exp 23 passes `&x, &y`.
16. **Use the `%p` format with a `(void*)` cast** when printing addresses.

## Possible Extensions (PBL Ideas from the Syllabus)

- Simple calculator or electricity bill calculator (Units I–II)
- Student result or inventory management with arrays (Unit III)
- Employee or library management with structures (Unit IV)
- Student record system with pointers, dynamic memory and file handling (Unit V)

## References

- Kernighan & Ritchie, *The C Programming Language*, 2nd ed.
- E. Balagurusamy, *Programming in ANSI C*
- Herbert Schildt, *C – The Complete Reference*, 4th ed.
- [NPTEL C course](https://onlinecourses.nptel.ac.in/e-learning/preview/noc22_cs101) | [Coursera: C for Everyone](https://www.coursera.org/learn/c-for-everyone)

## Author

**Manas Yogesh Suryawanshi** | PRN / Roll No:4 47 | Division: SOC 10
GitHub: [@Manas02-git](https://github.com/your-username)

> Submitted as part of the C Programming Lab coursework, A.Y. 2026–27.
