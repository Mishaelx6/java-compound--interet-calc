# Java Compound Interest Calculator

A simple Java console application that calculates compound interest based on user input.

## Description

This program calculates the final amount after compound interest is applied over a specified period. The user can input:
- Principal amount
- Annual interest rate (in percentage)
- Number of times interest is compounded per year
- Number of years

## Formula

The compound interest formula used is:
```
A = P(1 + r/n)^(nt)
```

Where:
- A = final amount
- P = principal amount
- r = annual interest rate (as decimal)
- n = number of times compounded per year
- t = number of years

## How to Run

1. Compile the Java file:
```bash
javac src/Main.java
```

2. Run the program:
```bash
java -cp src Main
```

3. Follow the prompts to enter the required values.

## Example Usage

```
Enter the principal amount:
1000
Enter the rate (in %):
5
Enter the number of times compounded per year:
12
Enter the number of years:
2
The amount is: 2 years is 1104.941335558327
```

## Project Structure

```
java-compound--interet-calc/
├── src/
│   └── Main.java
└── README.md
```
