# MIPS Calculator

A menu-driven integer calculator written in MIPS assembly for a computer architecture project. [View the assembly source](Project1_Calculator.asm).

## Run in QtSpim

1. Install [QtSpim from the SPIM project](https://spimsimulator.sourceforge.net/).
2. Open QtSpim, select **File → Reinitialize and Load File**, and open `Project1_Calculator.asm`. If the file picker hides it, show all files.
3. Click **Run** and enter your choices and operands in the console.

## Menu

| Choice | Operation |
| --- | --- |
| 1 | Add |
| 2 | Subtract |
| 3 | Multiply |
| 4 | Divide and display the quotient and remainder |
| 5 | Exit |

For choices 1–4, enter the first integer (A) and then the second (B). For example, choosing **4** and entering **17** and **5** prints `Result = 3   Remainder = 2`.

The menu repeats after each calculation. An invalid choice or a zero divisor displays an error and returns to the menu.
