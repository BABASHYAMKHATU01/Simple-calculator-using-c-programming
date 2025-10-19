#// Simple-calculator-using-c-programming
Simple C Calculator This repository contains a basic command-line calculator written in C. It supports multiple mathematical operations, including both standard arithmetic and advanced functions.  ✨ Features  ➕ Addition  ➖ Subtraction  ✖️ Multiplication  ➗ Division (with zero division check)  🟰 Modulus (%)  🔼 Power (x^y)  ❗ Factorial (n!) //
#include <stdio.h>
#include <stdlib.h>
#include <math.h>

long long factorial(int n) {
    if (n < 0) return -1;
    long long res = 1;
    for (int i = 2; i <= n; ++i) res *= i;
    return res;
}

int main(void) {
    printf("Simple C Calculator\n");
    printf("Supported operations:\n");
    printf("  +  addition\n");
    printf("  -  subtraction\n");
    printf("  *  multiplication\n");
    printf("  /  division\n");
    printf("  %  modulus (integers)\n");
    printf("  ^  power (x^y)\n");
    printf("  !  factorial (n!) - enter single integer as operand\n");
    printf("Type 'q' to quit.\n\n");
while (1) {
        char op;
        printf("Enter operation: ");
        if (scanf(" %c", &op) != 1) break;
        if (op == 'q' || op == 'Q') break;

        if (op == '!') {
            int n;
            printf("Enter integer: ");
            if (scanf(" %d", &n) != 1) {
                printf("Invalid input.\n");
                // clear stdin until newline
                int c; while ((c = getchar()) != '\n' && c != EOF);
                continue;
            }
            long long f = factorial(n);
            if (f < 0) printf("Factorial not defined for negative numbers.\n");
            else printf("%d! = %lld\n", n, f);
            continue;
        }

        double a, b;
        if (op == '%') {
            long long ai, bi;
            printf("Enter two integers separated by space: ");
            if (scanf(" %lld %lld", &ai, &bi) != 2) {
                printf("Invalid input.\n");
                int c; while ((c = getchar()) != '\n' && c != EOF);
                continue;
            }
            if (bi == 0) { printf("Error: division by zero in modulus.\n");
                continue;
            }
            printf("%lld %% %lld = %lld\n", ai, bi, ai % bi);
            continue;
        }

        printf("Enter two numbers separated by space: ");
        if (scanf(" %lf %lf", &a, &b) != 2) {
            printf("Invalid input.\n");
            int c; while ((c = getchar()) != '\n' && c != EOF);
            continue;
        }

        switch (op) {
            case '+': printf("%g + %g = %g\n", a, b, a + b); break;
            case '-': printf("%g - %g = %g\n", a, b, a - b); break;
            case '*': printf("%g * %g = %g\n", a, b, a * b); break;
            case '/':
                if (b == 0) printf("Error: division by zero.\n");
                else printf("%g / %g = %g\n", a, b, a / b);
                break;
            case '^':
            printf("%g ^ %g = %g\n", a, b, pow(a, b));
                break;
            default:
                printf("Unknown operation '%c'.\n", op);
        }
    }

    printf("Goodbye.\n");
    return 0;
}
