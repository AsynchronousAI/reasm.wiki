This is a fun tool to compile languages like C, C++, or Rust into Luau! 

Currently this **is not** able to port existing larger projects to Luau, for that I recommend something like [Wasynth](https://github.com/Rerumu/Wasynth).

## Example:
```c
int printf(const char *, ...);

long fibonacci(int n) {
    if (n <= 1)
        return n;
    else
        return fibonacci(n - 1) + fibonacci(n - 2);
}

int main() {
    int n = 100;

    printf("Fibonacci Sequence: ");

    for (int i = 0; i < n; i++) {
        printf("%d: %d ", i, (int)fibonacci(i));
    }

    return 0;
}
```
<img width="421" height="315" alt="Screenshot 2025-08-31 at 8 41 42 PM" src="https://github.com/user-attachments/assets/d2633628-0a04-4419-9346-0d3b08cc558c" />