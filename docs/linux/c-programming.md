
# Complete C Programming Course
### Based on *Programming in C (4th Edition)* by Stephen G. Kochan

---

## Course Structure

I'll teach you C programming from the ground up, following the textbook's proven approach. Each module builds on the previous one. Let's start!

---

## Module 1: Fundamentals & Your First Program

### What is C?
C was developed by Dennis Ritchie at AT&T Bell Labs in the early 1970s. It's a **higher-level, structured programming language** that also gives you low-level hardware access. Most of the Unix operating system was written in C!

### The Compilation Process
1. **Write** source code (`.c` file)
2. **Compile** — the compiler checks syntax/semantics, translates to assembly, then to object code
3. **Link** — combines your object code with library functions
4. **Execute** — run the final executable

```bash
gcc prog1.c -o prog1    # Compile
./prog1                  # Run
```

### Your First Program (Program 2.1)
```c
#include <stdio.h>

int main(void)
{
    printf("Programming is fun.\n");
    return 0;
}
```

**Key concepts:**
- `#include <stdio.h>` — brings in I/O functions like `printf()`
- `int main(void)` — program execution starts here; returns an integer
- `printf()` — displays output; `\n` is the newline character
- Every statement ends with a **semicolon** `;`
- `return 0;` — signals successful completion

### Displaying Variables (Program 2.4)
```c
#include <stdio.h>

int main(void)
{
    int sum;
    sum = 50 + 25;
    printf("The sum of 50 and 25 is %i\n", sum);
    return 0;
}
```
`%i` is a **format specifier** — it gets replaced by the value of the next argument.

### Comments
```c
/* This is a multi-line comment */
// This is a single-line comment
```

**📝 Exercise:** Write a program that subtracts 15 from 87 and displays the result with a message.

---

## Module 2: Variables, Data Types & Arithmetic

### Basic Data Types

| Type | Description | Example | printf |
|------|-------------|---------|--------|
| `int` | Integer | `12, -97, 0` | `%i` |
| `float` | Floating-point | `3.14, 1.7e4` | `%f` |
| `double` | Double precision | `8.44e+11` | `%e` or `%g` |
| `char` | Single character | `'a', ';', '0'` | `%c` |
| `_Bool` | Boolean (0 or 1) | `0, 1` | `%i` |

### Type Specifiers
```c
long int factorial;          // extended range
long long int maxStorage;    // at least 64 bits
short int smallValue;        // saves memory
unsigned int counter;        // positive only
```

### Variable Naming Rules
- Must begin with a letter or underscore
- Can contain letters, digits, underscores
- **Case-sensitive** — `sum`, `Sum`, and `SUM` are different
- Can't use reserved words (like `int`, `return`)

### Arithmetic Operators
```c
a + b    // addition
a - b    // subtraction
a * b    // multiplication
a / b    // division
a % b    // modulus (remainder) — integers only
```

**Precedence:** `*`, `/`, `%` before `+`, `-`. Use parentheses to override.

### Integer vs. Floating-Point Arithmetic
```c
int a = 25, b = 2;
float c = 25.0, d = 2.0;

a / b        // = 12 (integer division — decimal dropped!)
c / d        // = 12.5 (floating-point division)
```

### Type Cast Operator
```c
average = (float) gradeTotal / numberOfGrades;
```

### Assignment Operators
```c
count += 10;   // same as: count = count + 10;
count -= 5;    // same as: count = count - 5;
a /= b + c;    // same as: a = a / (b + c);
```

**📝 Exercise:** Convert 27°F to Celsius using `C = (F - 32) / 1.8`.

---

## Module 3: Program Looping

### The `for` Statement
```c
for (init_expression; loop_condition; loop_expression)
    program_statement;
```

**Example — 200th Triangular Number (Program 4.2):**
```c
#include <stdio.h>

int main(void)
{
    int n, triangularNumber = 0;

    for (n = 1; n <= 200; ++n)
        triangularNumber += n;

    printf("The 200th triangular number is %i\n", triangularNumber);
    return 0;
}
```

**Execution flow:**
1. Evaluate `init_expression` (once)
2. Check `loop_condition` — if false, exit
3. Execute body
4. Evaluate `loop_expression`
5. Return to step 2

### Relational Operators

| Operator | Meaning |
|----------|---------|
| `==` | Equal to |
| `!=` | Not equal to |
| `<` | Less than |
| `<=` | Less than or equal |
| `>` | Greater than |
| `>=` | Greater than or equal |

⚠️ **Don't confuse `==` (test) with `=` (assignment)!**

### Increment/Decrement Operators
```c
++n    // same as: n = n + 1
--n    // same as: n = n - 1
```

### Aligning Output — Field Width
```c
printf("%2i %i\n", n, triangularNumber);  // right-justify n in 2 columns
printf("%-2i %i\n", n, triangularNumber); // left-justify
```

### Program Input — `scanf()`
```c
int number;
printf("Enter a number: ");
scanf("%i", &number);    // Note the & before number!
```

### Nested `for` Loops (Program 4.5)
```c
for (counter = 1; counter <= 5; ++counter) {
    printf("What triangular number do you want? ");
    scanf("%i", &number);
    triangularNumber = 0;
    for (n = 1; n <= number; ++n)
        triangularNumber += n;
    printf("Triangular number %i is %i\n\n", number, triangularNumber);
}
```

### The `while` Statement
```c
while (expression)
    program_statement;
```
Equivalent to `for` when translated:
```c
init_expression;
while (loop_condition) {
    program_statements;
    loop_expression;
}
```

**Example — Greatest Common Divisor (Program 4.7):**
```c
while (v != 0) {
    temp = u % v;
    u = v;
    v = temp;
}
```

### The `do` Statement
```c
do
    program_statement;
while (loop_expression);
```
Guarantees the body executes **at least once**.

### `break` and `continue`
- `break;` — exits the loop immediately
- `continue;` — skips remaining statements, continues next iteration

**📝 Exercise:** Write a program that calculates the sum of the digits of an integer (e.g., 2155 → 13).

---

## Module 4: Making Decisions

### The `if` Statement
```c
if (expression)
    program_statement;
```

**Example — Absolute Value (Program 5.1):**
```c
if (number < 0)
    number = -number;
```

### The `if-else` Construct
```c
if (remainder == 0)
    printf("The number is even.\n");
else
    printf("The number is odd.\n");
```

### Compound Relational Tests
```c
if (grade >= 70 && grade <= 79)   // AND
    ++grades_70_to_79;

if (index < 0 || index > 99)      // OR
    printf("Error - index out of range\n");
```

**Leap year test (Program 5.5):**
```c
if ((year % 4 == 0 && year % 100 != 0) || year % 400 == 0)
    printf("It's a leap year.\n");
else
    printf("Nope, it's not a leap year.\n");
```

### Nested `if` Statements
```c
if (gameIsOver == 0)
    if (playerToMove == YOU)
        printf("Your Move\n");
    else
        printf("My Move\n");
```
An `else` associates with the **last un-elsed `if`**. Use braces to change association.

### The `else if` Construct (Program 5.6 — Sign Function)
```c
if (number < 0)
    sign = -1;
else if (number == 0)
    sign = 0;
else
    sign = 1;
```

### The `switch` Statement (Program 5.9)
```c
switch (operator) {
    case '+':
        printf("%.2f\n", value1 + value2);
        break;
    case '-':
        printf("%.2f\n", value1 - value2);
        break;
    case '*':
        printf("%.2f\n", value1 * value2);
        break;
    case '/':
        if (value2 == 0)
            printf("Division by zero.\n");
        else
            printf("%.2f\n", value1 / value2);
        break;
    default:
        printf("Unknown operator.\n");
        break;
}
```
- `break` exits the switch. **Forgetting it causes fall-through!**
- `default` handles unmatched cases.

### Boolean Variables
```c
#include <stdbool.h>
bool isPrime = true;

if (isPrime)
    printf("Prime!\n");
```

**In C, nonzero = TRUE, zero = FALSE.**

### The Conditional Operator
```c
condition ? expression1 : expression2

// Example:
maxValue = (a > b) ? a : b;
sign = (number < 0) ? -1 : ((number == 0) ? 0 : 1);
```

**📝 Exercise:** Write a program that acts as a simple printing calculator supporting `+`, `-`, `*`, `/`, `S` (set), `E` (end).

---

## Module 5: Working with Arrays

### Defining an Array
```c
int grades[100];          // 100 integers, indices 0–99
float averages[200];
char word[6] = { 'H', 'e', 'l', 'l', 'o', '!' };
```

⚠️ **C does NOT check array bounds** — be careful!

### Using Array Elements (Program 6.1)
```c
int values[10];
values[0] = 197;
values[2] = -100;
values[5] = 350;
values[3] = values[0] + values[5];   // 547
values[9] = values[5] / 10;          // 35
--values[2];                          // -101
```

### Array of Counters (Program 6.2)
```c
int ratingCounters[11], i, response;

for (i = 1; i <= 10; ++i)
    ratingCounters[i] = 0;

// When a response is entered:
++ratingCounters[response];    // Increment counter for that rating
```
*Why 11 elements?* Because ratings are 1–10, and we need index 10; element 0 is unused.

### Generating Fibonacci Numbers (Program 6.3)
```c
int Fibonacci[15], i;

Fibonacci[0] = 0;
Fibonacci[1] = 1;

for (i = 2; i < 15; ++i)
    Fibonacci[i] = Fibonacci[i-2] + Fibonacci[i-1];
```

### Generating Prime Numbers (Program 6.4)
```c
int p, i, primes[50], primeIndex = 2;
bool isPrime;

primes[0] = 2;
primes[1] = 3;

for (p = 5; p <= 50; p += 2) {
    isPrime = true;
    for (i = 1; isPrime && p / primes[i] >= primes[i]; ++i)
        if (p % primes[i] == 0)
            isPrime = false;
    if (isPrime) {
        primes[primeIndex] = p;
        ++primeIndex;
    }
}
```

### Initializing Arrays
```c
int counters[5] = { 0, 0, 0, 0, 0 };
int integers[5] = { 0, 1, 2, 3, 4 };
char letters[5] = { 'a', 'b', 'c', 'd', 'e' };
float sample_data[500] = { 100.0, 300.0, 500.5 };  // rest = 0

// Designated initializers:
int a[10] = { [9] = 1234, [2] = 3, [1] = 2, [0] = 1 };
```

### Character Arrays
```c
char word[] = { 'H', 'e', 'l', 'l', 'o', '!' };  // size auto = 6
```

### Base Conversion (Program 6.7)
```c
const char baseDigits[16] = {
    '0','1','2','3','4','5','6','7','8','9','A','B','C','D','E','F'
};
int convertedNumber[64];
int nextDigit, base, index = 0;

// Get number and base...

do {
    convertedNumber[index] = numberToConvert % base;
    ++index;
    numberToConvert = numberToConvert / base;
} while (numberToConvert != 0);

// Display in reverse:
for (--index; index >= 0; --index) {
    nextDigit = convertedNumber[index];
    printf("%c", baseDigits[nextDigit]);
}
```

### The `const` Qualifier
```c
const double pi = 3.141592654;
// pi = pi / 2;  // Error!
```

### Multidimensional Arrays
```c
int M[4][5];    // 4 rows, 5 columns

// Initialize:
int M[4][5] = {
    { 10,  5, -3, 17, 82 },
    {  9,  0,  0,  8, -7 },
    { 32, 20,  1,  0, 14 },
    {  0,  0,  8,  7,  6 }
};
```

### Variable-Length Arrays (C99)
```c
int numFibs;
scanf("%i", &numFibs);
unsigned long long int Fibonacci[numFibs];
```

**📝 Exercise:** Write a program that calculates the average of an array of 10 floating-point values.

---

## Module 6: Working with Functions

### Defining a Function (Program 7.1)
```c
void printMessage(void)
{
    printf("Programming is fun.\n");
}

int main(void)
{
    printMessage();
    return 0;
}
```

### Function with Arguments (Program 7.4)
```c
void calculateTriangularNumber(int n)
{
    int i, triangularNumber = 0;

    for (i = 1; i <= n; ++i)
        triangularNumber += i;

    printf("Triangular number %i is %i\n", n, triangularNumber);
}

int main(void)
{
    calculateTriangularNumber(10);
    calculateTriangularNumber(20);
    calculateTriangularNumber(50);
    return 0;
}
```

### Function Prototype Declaration
```c
void calculateTriangularNumber(int n);   // Tells compiler: returns void, takes int
```
**Always declare functions before calling them!**

### Automatic Local Variables
Variables defined inside a function are **automatic** — created each call, destroyed on return. Their values are **local** to the function.

### Returning Function Results (Program 7.6)
```c
int gcd(int u, int v)
{
    int temp;
    while (v != 0) {
        temp = u % v;
        u = v;
        v = temp;
    }
    return u;
}

int main(void)
{
    int result;
    result = gcd(150, 35);        // 5
    printf("The gcd of 150 and 35 is %i\n", result);
    printf("The gcd of 83 and 240 is %i\n", gcd(83, 240));  // 1
    return 0;
}
```
- A function can only return **one value**.
- If return type omitted, compiler assumes `int` (but always declare it!).
- `void` means no value returned.

### Functions Calling Functions (Program 7.8)
```c
float absoluteValue(float x)
{
    if (x < 0) x = -x;
    return x;
}

float squareRoot(float x)
{
    const float epsilon = .00001;
    float guess = 1.0;

    while (absoluteValue(guess * guess - x) >= epsilon)
        guess = (x / guess + guess) / 2.0;

    return guess;
}
```
This is **top-down programming** — `main()` calls `squareRoot()`, which calls `absoluteValue()`.

### Functions and Arrays (Program 7.10)
```c
int minimum(int values[], int numberOfElements)
{
    int minValue, i;
    minValue = values[0];

    for (i = 1; i < numberOfElements; ++i)
        if (values[i] < minValue)
            minValue = values[i];

    return minValue;
}
```
⚠️ **Arrays are passed by reference** — changes made inside the function affect the original array! Individual elements, however, are passed by value.

### Sorting an Array (Program 7.12)
```c
void sort(int a[], int n)
{
    int i, j, temp;

    for (i = 0; i < n - 1; ++i)
        for (j = i + 1; j < n; ++j)
            if (a[i] > a[j]) {
                temp = a[i];
                a[i] = a[j];
                a[j] = temp;
            }
}
```

### Multidimensional Arrays & Functions (Program 7.14)
```c
void scalarMultiply(int nRows, int nCols,
                    int matrix[nRows][nCols], int scalar)
{
    int row, column;

    for (row = 0; row < nRows; ++row)
        for (column = 0; column < nCols; ++column)
            matrix[row][column] *= scalar;
}
```

### Global Variables
Declared **outside any function** — accessible to all functions in the file.
```c
int convertedNumber[64];
long int numberToConvert;
int base;
int digit = 0;
```

### Automatic vs. Static Variables (Program 7.16)
```c
void auto_static(void)
{
    int autoVar = 1;              // Created/destroyed each call
    static int staticVar = 1;     // Retains value between calls

    printf("automatic = %i, static = %i\n", autoVar, staticVar);
    ++autoVar;
    ++staticVar;
}
```
Output:
```
automatic = 1, static = 1
automatic = 1, static = 2
automatic = 1, static = 3
automatic = 1, static = 4
automatic = 1, static = 5
```

### Recursive Functions (Program 7.17)
```c
unsigned long int factorial(unsigned int n)
{
    unsigned long int result;

    if (n == 0)
        result = 1;
    else
        result = n * factorial(n - 1);

    return result;
}
```
**Factorial(3)** unfolds as:
```
factorial(3) = 3 * factorial(2)
             = 3 * 2 * factorial(1)
             = 3 * 2 * 1 * factorial(0)
             = 3 * 2 * 1 * 1
             = 6
```

**📝 Exercise:** Write a function `prime()` that returns 1 if its argument is prime, 0 otherwise.

---

## Module 7: Working with Structures

### Defining a Structure (Program 8.1)
```c
struct date
{
    int month;
    int day;
    int year;
};

struct date today;
today.month = 9;
today.day = 25;
today.year = 2015;
```

### Using Structures in Expressions
```c
century = today.year / 100 + 1;

if (today.month == 1 && today.day == 1)
    printf("Happy New Year!!!\n");
```

### Functions and Structures (Program 8.4)
```c
struct date dateUpdate(struct date today)
{
    struct date tomorrow;
    int numberOfDays(struct date d);

    if (today.day != numberOfDays(today)) {
        tomorrow.day = today.day + 1;
        tomorrow.month = today.month;
        tomorrow.year = today.year;
    }
    else if (today.month == 12) {   // end of year
        tomorrow.day = 1;
        tomorrow.month = 1;
        tomorrow.year = today.year + 1;
    }
    else {                           // end of month
        tomorrow.day = 1;
        tomorrow.month = today.month + 1;
        tomorrow.year = today.year;
    }

    return tomorrow;
}
```
⚠️ Unlike arrays, **structures are passed by value** — changes inside a function don't affect the original.

### Initializing Structures
```c
struct date today = { 7, 2, 2015 };
struct time this_time = { 3, 29, 55 };

// Designated initializers:
struct time time1 = { .hour = 12, .minutes = 10 };
struct date today = { .year = 2015 };
```

### Compound Literals
```c
today = (struct date) { 9, 25, 2015 };
today = (struct date) { .month = 9, .day = 25, .year = 2015 };
```

### Arrays of Structures (Program 8.6)
```c
struct time testTimes[5] = {
    { 11, 59, 59 },
    { 12, 0, 0 },
    { 1, 29, 59 },
    { 23, 59, 59 },
    { 19, 12, 27 }
};

for (i = 0; i < 5; ++i) {
    printf("Time is %.2i:%.2i:%.2i",
           testTimes[i].hour, testTimes[i].minutes, testTimes[i].seconds);
    testTimes[i] = timeUpdate(testTimes[i]);
    // ...
}
```

### Structures Containing Structures
```c
struct dateAndTime
{
    struct date sdate;
    struct time stime;
};

struct dateAndTime event;
event.sdate = dateUpdate(event.sdate);
event.stime = timeUpdate(event.stime);
event.sdate.month = 10;
++event.stime.seconds;
```

### Structures Containing Arrays (Program 8.7)
```c
struct month
{
    int numberOfDays;
    char name[3];
};

const struct month months[12] = {
    { 31, {'J', 'a', 'n'} },
    { 28, {'F', 'e', 'b'} },
    // ...
};
```

**📝 Exercise:** Write a program that calculates the number of elapsed days between two dates.

---

## Module 8: Character Strings

### Arrays of Characters
```c
char word[] = { 'H', 'e', 'l', 'l', 'o', '!' };
```

### Variable-Length Character Strings
The **null character** `'\0'` marks the end of a string:
```c
const char word[] = { 'H', 'e', 'l', 'l', 'o', '!', '\0' };
```

### Counting Characters (Program 9.2)
```c
int stringLength(const char string[])
{
    int count = 0;

    while (string[count] != '\0')
        ++count;

    return count;
}
```

### Initializing and Displaying
```c
char word[] = "Hello!";    // Compiler adds '\0' automatically

printf("%s\n", word);      // %s displays a null-terminated string
```

### Concatenating Strings (Program 9.3)
```c
void concat(char result[], const char str1[], const char str2[])
{
    int i, j;

    for (i = 0; str1[i] != '\0'; ++i)
        result[i] = str1[i];

    for (j = 0; str2[j] != '\0'; ++j)
        result[i + j] = str2[j];

    result[i + j] = '\0';
}
```

### Testing Two Strings for Equality (Program 9.4)
```c
bool equalStrings(const char s1[], const char s2[])
{
    int i = 0;

    while (s1[i] == s2[i] && s1[i] != '\0' && s2[i] != '\0')
        ++i;

    if (s1[i] == '\0' && s2[i] == '\0')
        return true;
    else
        return false;
}
```

### Inputting Character Strings
```c
char string[81];
scanf("%s", string);          // Reads up to whitespace
scanf("%80s", string);        // Max 80 chars (safer)
```

### Single-Character Input — `getchar()`
```c
char c;
c = getchar();    // Returns next character, or EOF
```

### Reading Lines (Program 9.6)
```c
void readLine(char buffer[])
{
    char character;
    int i = 0;

    do {
        character = getchar();
        buffer[i] = character;
        ++i;
    } while (character != '\n');

    buffer[i - 1] = '\0';
}
```

### The Null String
```c
char buffer[100] = "";    // Empty string (just '\0')
```

### Escape Characters

| Escape | Meaning |
|--------|---------|
| `\a` | Alert (bell) |
| `\b` | Backspace |
| `\f` | Form feed |
| `\n` | Newline |
| `\r` | Carriage return |
| `\t` | Horizontal tab |
| `\v` | Vertical tab |
| `\\` | Backslash |
| `\"` | Double quote |
| `\'` | Single quote |
| `\nnn` | Octal character code |
| `\xnn` | Hexadecimal character code |

### Counting Words (Program 9.7)
```c
int countWords(const char string[])
{
    int i, wordCount = 0;
    bool lookingForWord = true;

    for (i = 0; string[i] != '\0'; ++i) {
        if (alphabetic(string[i])) {
            if (lookingForWord) {
                ++wordCount;
                lookingForWord = false;
            }
        }
        else
            lookingForWord = true;
    }

    return wordCount;
}
```

### Character Operations
```c
// Convert digit character to integer:
intValue = c - '0';

// Convert lowercase to uppercase:
c = c - 'a' + 'A';

// String to integer (Program 9.11)
int strToInt(const char string[])
{
    int i, intValue, result = 0;

    for (i = 0; string[i] >= '0' && string[i] <= '9'; ++i) {
        intValue = string[i] - '0';
        result = result * 10 + intValue;
    }

    return result;
}
```

**📝 Exercise:** Write a function `substring()` that extracts a portion of a character string.

---

## Module 9: Pointers

### Pointers and Indirection
A **pointer** provides an indirect means of accessing a value.
```c
int count = 10;
int *int_pointer;          // Declare pointer to int

int_pointer = &count;      // & is the address operator
x = *int_pointer;          // * is the indirection operator — x = 10
```

### Defining a Pointer Variable (Program 10.1)
```c
int count = 10, x;
int *int_pointer;

int_pointer = &count;
x = *int_pointer;

printf("count = %i, x = %i\n", count, x);   // count = 10, x = 10
```

### More Pointer Basics (Program 10.2)
```c
char c = 'Q';
char *char_pointer = &c;

printf("%c %c\n", c, *char_pointer);   // Q Q

c = '/';
printf("%c %c\n", c, *char_pointer);   // / /

*char_pointer = '(';
printf("%c %c\n", c, *char_pointer);   // ( (
```

### Using Pointers in Expressions (Program 10.3)
```c
int i1, i2;
int *p1, *p2;

i1 = 5;
p1 = &i1;
i2 = *p1 / 2 + 10;    // i2 = 5 / 2 + 10 = 12
p2 = p1;               // p2 also points to i1
```

### Pointers and Structures (Program 10.4)
```c
struct date today, *datePtr;
datePtr = &today;

datePtr->month = 9;    // -> is the structure pointer operator
datePtr->day = 25;
datePtr->year = 2015;
```
`(*datePtr).day` is equivalent to `datePtr->day`.

### Structures Containing Pointers (Program 10.5)
```c
struct intPtrs
{
    int *p1;
    int *p2;
};

struct intPtrs pointers;
int i1 = 100, i2;

pointers.p1 = &i1;
pointers.p2 = &i2;
*pointers.p2 = -97;
```

### Linked Lists (Program 10.7)
```c
struct entry
{
    int value;
    struct entry *next;
};

struct entry n1, n2, n3;
struct entry *list_pointer = &n1;

n1.value = 100;
n1.next = &n2;
n2.value = 200;
n2.next = &n3;
n3.value = 300;
n3.next = (struct entry *) 0;   // Null pointer marks end

while (list_pointer != (struct entry *) 0) {
    printf("%i\n", list_pointer->value);
    list_pointer = list_pointer->next;
}
```

### `const` and Pointers
```c
char * const charPtr = &c;        // Constant pointer — can't change pointer
const char *charPtr = &c;         // Pointer to constant — can't change value
const char * const charPtr = &c;  // Both constant
```

### Pointers and Functions (Program 10.8, 10.9)
```c
void test(int *int_pointer)
{
    *int_pointer = 100;    // Changes the original value!
}

void exchange(int * const pint1, int * const pint2)
{
    int temp;
    temp = *pint1;
    *pint1 = *pint2;
    *pint2 = temp;
}
```

### Pointers and Arrays (Program 10.11)
```c
int arraySum(int array[], const int n)
{
    int sum = 0, *ptr;
    int * const arrayEnd = array + n;

    for (ptr = array; ptr < arrayEnd; ++ptr)
        sum += *ptr;

    return sum;
}
```
**Key relationship:** `*(valuesPtr + i)` is equivalent to `values[i]`.

### Pointers to Character Strings (Program 10.13)
```c
void copyString(char *to, char *from)
{
    while (*from)
        *to++ = *from++;
    *to = '\0';
}
```

### Increment/Decrement Operators Revisited
```c
j = ++i;    // Pre-increment: i incremented first, then assigned
j = i++;    // Post-increment: i assigned first, then incremented

*to++ = *from++;    // Copy then increment both pointers
```

### Operations on Pointers
```c
p = &x[99];
n = p - x;          // n = 99 (index of element)

// String length using pointer subtraction (Program 10.15)
int stringLength(const char *string)
{
    const char *cptr = string;
    while (*cptr)
        ++cptr;
    return cptr - string;
}
```

### Pointers to Functions
```c
int (*fnPtr)(void);    // Pointer to function returning int, taking no args
fnPtr = lookup;
entry = fnPtr();
```

**📝 Exercise:** Write a function `insertEntry()` to insert a new entry into a linked list.

---

## Module 10: Operations on Bits

### Bit Operators

| Operator | Meaning |
|----------|---------|
| `&` | Bitwise AND |
| `\|` | Bitwise Inclusive-OR |
| `^` | Bitwise Exclusive-OR |
| `~` | Ones Complement |
| `<<` | Left Shift |
| `>>` | Right Shift |

### Bitwise AND
```c
w1 = 25;    // 0000000000011001
w2 = 77;    // 0000000001001101
w3 = w1 & w2;  // 0000000000001001 = 9
```
Used for **masking** — set specific bits to 0.

### Bitwise Inclusive-OR
```c
w1 = 0431;   // 100 011 001
w2 = 0152;   // 001 101 010
w3 = w1 | w2; // 101 111 011 = 0573
```
Used to **set specific bits to 1**.

### Bitwise Exclusive-OR (XOR)
```c
w1 = 0536;   // 101 011 110
w2 = 0266;   // 010 110 110
w3 = w1 ^ w2; // 111 101 000 = 0750
```
**Exchange two values without temp:**
```c
i1 ^= i2;
i2 ^= i1;
i1 ^= i2;
```

### Ones Complement
```c
w1 = 0122457;
~w1 = 0055320;   // All bits flipped
```

### Left Shift `<<`
```c
w1 = 3;          // 000 011
w1 = w1 << 1;    // 000 110 = 6 (multiplies by 2)
```

### Right Shift `>>`
```c
w1 = 0xF777EE22;
w1 >>= 1;        // 0x7BBBF711 (unsigned)
```

### Shift Function (Program 11.3)
```c
unsigned int shift(unsigned int value, int n)
{
    if (n > 0)      // left shift
        value <<= n;
    else            // right shift
        value >>= -n;
    return value;
}
```

### Rotating Bits (Program 11.4)
```c
unsigned int rotate(unsigned int value, int n)
{
    unsigned int result, bits;

    // scale down the shift count to a defined range
    if (n > 0)
        n = n % 32;
    else
        n = -(-n % 32);

    if (n == 0)
        result = value;
    else if (n > 0) {   // left rotate
        bits = value >> (32 - n);
        result = value << n | bits;
    }
    else {              // right rotate
        n = -n;
        bits = value << (32 - n);
        result = value >> n | bits;
    }

    return result;
}
```

### Bit Fields
```c
struct packed_struct
{
    unsigned int :3;
    unsigned int f1:1;
    unsigned int f2:1;
    unsigned int f3:1;
    unsigned int type:8;
    unsigned int index:18;
};

struct packed_struct packed_data;
packed_data.type = 7;
n = packed_data.type;
```

**📝 Exercise:** Write a function `bitpat_search()` that searches for a bit pattern inside an integer.

---

## Module 11: The Preprocessor

### The `#define` Statement (Program 12.1)
```c
#define YES 1
#define NO 0
#define PI 3.141592654
#define MAXIMUM_DATAVALUES 1000

// Usage:
gameOver = YES;
if (gameOver == NO) ...
float dataValues[MAXIMUM_DATAVALUES];
```

### Program Extendability
```c
#define MAXIMUM_DATAVALUES 1000
float dataValues[MAXIMUM_DATAVALUES];

for (i = 0; i < MAXIMUM_DATAVALUES; ++i) ...
// Change ONE line to resize the array!
```

### Macros with Arguments
```c
#define SQUARE(x) ((x) * (x))
#define MAX(a,b) (((a) > (b)) ? (a) : (b))
#define IS_LOWER_CASE(x) (((x) >= 'a') && ((x) <= 'z'))
#define TO_UPPER(x) (IS_LOWER_CASE(x) ? (x) - 'a' + 'A' : (x))
```
⚠️ **Always parenthesize macro arguments!**

### Variable Number of Arguments
```c
#define debugPrintf(...) printf("DEBUG: " __VA_ARGS__);
```

### The `#` Operator
```c
#define str(x) # x
str(testing)    // becomes "testing"

#define printint(var) printf(# var " = %i\n", var)
printint(count);  // becomes printf("count" " = %i\n", count);
```

### The `##` Operator
```c
#define printx(n) printf("%i\n", x ## n)
printx(20);    // becomes printf("%i\n", x20);
```

### The `#include` Statement
```c
#include <stdio.h>      // System header
#include "metric.h"     // User header (current directory first)
```

### Conditional Compilation (Program 17.1)
```c
#ifdef DEBUG
    fprintf(stderr, "Number of integers read = %i\n", nread);
    fprintf(stderr, "i = %i, j = %i, k = %i\n", i, j, k);
#endif

#ifndef _MYSTDIO_H
#define _MYSTDIO_H
    // header contents
#endif
```

### The `#if` and `#elif` Statements
```c
#if OS == 1      // Mac OS
    ...
#elif OS == 2    // Windows
    ...
#elif OS == 3    // Linux
    ...
#else
    ...
#endif

#if defined(DEBUG)
    ...
#endif
```

### The `#undef` Statement
```c
#undef LINUX    // Removes the definition
```

**📝 Exercise:** Define a macro `MAX3` that gives the maximum of three values.

---

## Module 12: Advanced Topics

### Enumerated Data Types (Program 13.1)
```c
enum month { January = 1, February, March, April, May, June,
             July, August, September, October, November, December };

enum month aMonth;
aMonth = February;    // Value 2

enum direction { up, down, left = 10, right };  // up=0, down=1, left=10, right=11
```

### The `typedef` Statement
```c
typedef int Counter;
Counter j, n;

typedef char Linebuf[81];
Linebuf text, inputLine;    // Both are char[81]

typedef struct {
    float x;
    float y;
} Point;

Point origin = { 0.0, 0.0 }, currentPoint;
```

### Data Type Conversions
```c
// Automatic conversion order:
// long double > double > float > int > short/char

float f = 1.00;
short int i = 100;
long int l = 500L;
double d = 15.00;

// f * i + l / s — evaluated step by step
```

### Unions
```c
union mixed
{
    char c;
    float f;
    int i;
};

union mixed x;
x.c = 'K';
x.f = 786.3869;
x.i = count / 2;

// Only ONE value stored at a time
```

### Command-Line Arguments (Program 16.1)
```c
int main(int argc, char *argv[])
{
    // argc = argument count
    // argv[0] = program name
    // argv[1], argv[2], ... = arguments

    if (argc != 3) {
        fprintf(stderr, "Need two file names\n");
        return 1;
    }

    // argv[1], argv[2] are the file names
}
```
Usage: `copyf foo foo1`

### Dynamic Memory Allocation
```c
#include <stdlib.h>

int *intPtr;
intPtr = (int *) calloc(sizeof(int), 1000);   // 1000 ints, zeroed
// or
intPtr = (int *) malloc(1000 * sizeof(int));  // 1000 ints, not zeroed

if (intPtr == NULL) {
    fprintf(stderr, "calloc failed\n");
    exit(EXIT_FAILURE);
}

// Use like an array:
for (p = intPtr; p < intPtr + 1000; ++p)
    *p = -1;

// Free when done:
free(intPtr);
```

### The `sizeof` Operator
```c
sizeof(int)                    // 4 on most systems
sizeof(x)                      // size of x
sizeof(struct dataEntry)       // size of struct
sizeof(data) / sizeof(data[0]) // number of elements in array
```

### The `goto` Statement (avoid!)
```c
goto out_of_data;
...
out_of_data: printf("Unexpected end of data.\n");
```

### The `null` Statement
```c
while ((*text++ = getchar()) != '\n')
    ;    // Null statement — all work done in condition
```

**📝 Exercise:** Write a file copy program using command-line arguments.

---

## Module 13: Debugging Programs

### Debugging with the Preprocessor (Program 17.1)
```c
#define DEBUG

#ifdef DEBUG
    fprintf(stderr, "Number of integers read = %i\n", nread);
#endif
```
Compile with `gcc -D DEBUG debug.c` to enable debugging.

### Debug Macro
```c
#define DEBUG(fmt, ...) fprintf(stderr, fmt, __VA_ARGS__)

DEBUG("process (%i, %i)\n", i1, i2);
```

### Using gdb
```bash
gcc -g program.c          # Compile with debugging info
gdb a.out                 # Start gdb

(gdb) run                 # Run program
(gdb) list 9              # Show lines around line 9
(gdb) print sum           # Print variable
(gdb) break main          # Set breakpoint
(gdb) step                # Single step
(gdb) continue            # Continue execution
(gdb) backtrace           # Stack trace
(gdb) quit                # Exit
```

---

## Module 14: Object-Oriented Programming (Brief Intro)

### C Version (Program 18.1)
```c
typedef struct {
    int numerator;
    int denominator;
} Fraction;

Fraction myFract;
myFract.numerator = 1;
myFract.denominator = 3;
```

### Objective-C Version (Program 18.2)
```objc
@interface Fraction: Object
{
    int numerator;
    int denominator;
}
-(void) setNumerator: (int) n;
-(void) setDenominator: (int) d;
-(void) print;
@end

Fraction *myFract = [Fraction new];
[myFract setNumerator: 1];
[myFract setDenominator: 3];
[myFract print];
```

### C++ Version (Program 18.3)
```cpp
class Fraction {
private:
    int numerator;
    int denominator;
public:
    void setNumerator(int num);
    void setDenominator(int denom);
    void print(Fraction f);
};

Fraction myFract;
myFract.setNumerator(1);
myFract.setDenominator(3);
myFract.print(myFract);
```

### C# Version (Program 18.4)
```csharp
class Fraction {
    private int numerator;
    private int denominator;
    public int Numerator {
        get { return numerator; }
        set { numerator = value; }
    }
    public void print() {
        Console.WriteLine("The value is {0}/{1}", numerator, denominator);
    }
}

Fraction myFract = new Fraction();
myFract.Numerator = 1;
myFract.Denominator = 3;
myFract.print();
```

---

## Summary of Key Concepts

| Module | Key Takeaway |
|--------|-------------|
| 1 | C compiles to machine code; `printf()` displays output |
| 2 | Data types: `int`, `float`, `double`, `char`; integer division truncates |
| 3 | Loops: `for`, `while`, `do`; `break`/`continue` control flow |
| 4 | Decisions: `if`, `else if`, `switch`, conditional operator |
| 5 | Arrays: zero-indexed, fixed-size, no bounds checking |
| 6 | Functions: modular code; arrays passed by reference, structures by value |
| 7 | Structures: group related data; `->` operator for pointers |
| 8 | Strings: null-terminated char arrays; `%s` format |
| 9 | Pointers: indirect access; `&` address-of, `*` dereference |
| 10 | Bits: bitwise operators, masks, shifts, bit fields |
| 11 | Preprocessor: `#define`, macros, conditional compilation |
| 12 | Advanced: enums, typedef, unions, command-line args, dynamic memory |
| 13 | Debugging: `gdb`, preprocessor debug macros |
| 14 | OOP: objects, classes, methods (C++, C#, Objective-C) |

---

## Practice Projects

1. **Calculator** — implement a printing calculator with `+`, `-`, `*`, `/`
2. **Word Counter** — count words in a text file
3. **Dictionary** — build a small dictionary with lookup
4. **Linked List** — implement insert, remove, search
5. **File Copy** — copy files with command-line arguments
6. **Prime Generator** — generate primes using Sieve of Eratosthenes
7. **Matrix Operations** — transpose, multiply matrices
8. **String Library** — implement `strlen`, `strcpy`, `strcat`, `strcmp`

---

## Next Steps

1. **Type in and run every program** from the textbook
2. **Do all the exercises** at the end of each chapter
3. **Build small projects** — start with the practice projects above
4. **Read the appendices** — they contain valuable reference material
5. **Explore the standard library** — learn `string.h`, `math.h`, `stdlib.h`

Would you like me to go deeper into any specific module, provide more examples, or help you with a particular exercise?
