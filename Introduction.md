# Starting with C code.
Let us start by writing a simple `"Hello, World!"` in C!

## Step 1. Writing your C Code.
```c
int printf(const char *, ...);

int main(){
   printf("Hello, World!");
   return 0;
}
```
> [!NOTE]
> Only certain functions are built into the runtime (`printf` & `malloc`). Other functions (or custom ones 👀) will need a manual implementation and bindings.

## Step 2. Compiling to ASM
We can then compile into an assembly file:
```bash
clang -S -march=rv32im -target riscv32-unknown-elf main.c -o main.s
```
Certain parameters like `-O3` can also be used to perform assembly level optimizations.

> [!IMPORTANT]
> The compiled code **MUST** be `RV32IM` which means `RISC-V, 32bit, Integer, Multiplication`. In the future floating point & vectors could make an addition.
## Step 3. Making Luau Code
```bash
reasm main.s -o main.luau
```
> These options also exists:
> - **--comments**: This will annotate the generated code with the original ASM instructions.
> - **--trace**: A much more *extreme* option which will log every update to the ***Program Counter***.
## Step 4. Running the Luau Code
You should now have a `main.luau` file which when ran successfully prints `"Hello, World!"`!
<img width="581" height="89" alt="Screenshot 2025-08-31 at 8 59 01 PM" src="https://github.com/user-attachments/assets/fe0f7ce3-ae15-490b-b10c-e7bd7475f9a8" />
