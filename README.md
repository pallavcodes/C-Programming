# C-Programming
My C programming practice, programs and projects as a B.Tech student
a# C programming practice

I’m Pallav, a first-year B.Tech student at DIT University. I’m using this repository to keep track of the C programs I write and what I learn from them.

## 01 · Reading an integer

[read_number.c](01-input-output/read_number.c) reads a whole number from the keyboard and prints it back.

- `int number` reserves space for an integer.
- `scanf("%d", &number)` uses the address of that variable to store the input.
- `printf` displays its value.

### Compile and run with GCC

From the repository folder, run the following command.

```sh
gcc -std=c11 -Wall -Wextra 01-input-output/read_number.c -o read_number
```

Run `./read_number` on Linux or macOS, or `.\read_number.exe` in Windows PowerShell.

### Example

```text
Enter a number: 42
You entered: 42
```

This first version expects a valid integer in the range of an `int`. My next exercise is to check whether `scanf` returns 1 before printing the value.
