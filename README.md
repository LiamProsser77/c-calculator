# c-calculator
A simple calculator written in C that runs in your terminal

<img width="305" height="250" alt="Screenshot-calc" src="https://github.com/user-attachments/assets/908c86f4-1c83-48c9-b446-e4b8ab11d666" />


## Install

<details>
  <summary><strong>First command</strong></summary>
<p>Enter this first command in the Terminal:</p>

```bash
cat > main.c <<'EOF'
#include <stdio.h>
#include <stdlib.h>
#include <ctype.h>
#include <string.h>
#include <math.h>

void spaces(char **p) {
    while (isspace((unsigned char)**p)) (*p)++;
}

double expression(char **p, int *error);

double number(char **p, int *error) {
    spaces(p);

    if (**p == '+') {
        (*p)++;
        return number(p, error);
    }

    if (**p == '-') {
        (*p)++;
        return -number(p, error);
    }

    if (**p == '(') {
        (*p)++;
        double result = expression(p, error);
        spaces(p);

        if (**p != ')') {
            *error = 1;
            return 0;
        }

        (*p)++;
        return result;
    }

    // SQRT SUPPORT
    if (strncmp(*p, "sqrt", 4) == 0) {
        *p += 4;
        spaces(p);

        if (**p != '(') {
            *error = 1;
            return 0;
        }

        (*p)++;
        double value = expression(p, error);
        spaces(p);

        if (**p != ')') {
            *error = 1;
            return 0;
        }

        (*p)++;

        if (value < 0) {
            *error = 1;
            return 0;
        }

        return sqrt(value);
    }

    char *end;
    double value = strtod(*p, &end);

    if (end == *p) {
        *error = 1;
        return 0;
    }

    *p = end;
    return value;
}

double term(char **p, int *error) {
    double result = number(p, error);

    while (!*error) {
        spaces(p);

        char op = **p;
        if (op != '*' && op != '/') break;

        (*p)++;
        double next = number(p, error);

        if (*error) break;

        if (op == '*') {
            result *= next;
        } else {
            if (next == 0) {
                *error = 2;
                return 0;
            }
            result /= next;
        }
    }

    return result;
}

double expression(char **p, int *error) {
    double result = term(p, error);

    while (!*error) {
        spaces(p);

        char op = **p;
        if (op != '+' && op != '-') break;

        (*p)++;
        double next = term(p, error);

        if (*error) break;

        if (op == '+') result += next;
        else result -= next;
    }

    return result;
}

int main(void) {
    char input[512];

    printf("============================\n");
    printf("       C CALCULATOR\n");
    printf("============================\n");

    while (1) {
        printf("\nMath: ");
        fflush(stdout);

        if (!fgets(input, sizeof(input), stdin)) break;

        if (strcmp(input, "q\n") == 0 ||
            strcmp(input, "q") == 0) {
            break;
        }

        char *p = input;
        int error = 0;

        double result = expression(&p, &error);
        spaces(&p);

        if (error == 2) {
            printf("Cannot divide by zero.\n");
        } else if (error || *p != '\0') {
            printf("Invalid equation. Try again.\n");
        } else {
            printf("%.10g\n", result);
        }
    }

    printf("\nCalculator closed.\n");
    return 0;
}
EOF
```
</details>

<details>
  <summary><strong>Compile it</strong></summary>
  <p> Run this after:</p>

```
clang main.c -o calculator
```
</details>

<details>
  <summary><strong>Run it</strong></summary>
<p> Run this after:</p>
  
```
./calculator
```
</details>

**Your calculator is now running in your terminal!** 

## Quit the program
To quit your calculator press **q** and it will stop it.


## c-calculator supports:

**Linux Terminal (Any disro),**
**Windows Terminal,**
**MacOS Terminal,**
**Termux (ChromeOS app)**


## Features 

* Can take up to as many numbers as you want at a time
* Has +, -, *, and / and also sqrt Also with many other symbols
* 64 bit calculator
* Created in C
* Q to quit program
* Tells you when there is an error
* When doing sqrt equation do sqrt (NUMBER)


