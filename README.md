# Python & Bash Assignment

Practice programs for core Python concepts: conditional statements, dictionaries and file handling (writing and reading files).

**Author:** Praful Barsagade
**Python version:** 3.14.6 (any Python 3.x works)
**Editor:** Visual Studio Code

## Files

| File | Description |
|------|-------------|
| `task1_grade_checker.py` | Takes a score and prints the grade (A, B, C, D or F) using `if / elif / else`. |
| `task2_student_grades.py` | Menu program that stores student names and grades in a dictionary. You can add a student, update a grade, or print all grades. |
| `task3_write_file.py` | Creates `sample_file.txt` and writes text into it using `open()` and `write()`. |
| `task4_read_file.py` | Opens `sample_file.txt` in read mode and prints its content using `read()`. |
| `sample_file.txt` | Text file created by Task 3. |
| `Documentation.md` | Step-by-step explanation of each task. |

## How to Run

Open a terminal in this folder and run each program:

```bash
python task1_grade_checker.py
python task2_student_grades.py
python task3_write_file.py
python task4_read_file.py
```

On Windows PowerShell use `python .\task1_grade_checker.py` (and so on).

**Important:** run `task3_write_file.py` before `task4_read_file.py`, because Task 4 reads the file that Task 3 creates.

### Example: Task 1

```
Enter your score: 95
Grade: A
```

### Example: Task 2 menu

```
1. Add student
2. Update grade
3. Print all grades
4. Exit
```

## Requirements

- Python 3 (no extra libraries needed)

## Author

Praful Barsagade
