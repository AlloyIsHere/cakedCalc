# cakedCalc

It's a calculator that lets you type in english expressions (um thats all pretty basic tbh)

**Web demo:** https://alloyishere.github.io/cakedCalc/

## Features


(js copy pasted it from the `help` menu XD):
CakedCalc understands:

Operators
- `+  -  *  /`       add, subtract, multiply, divide
- %                remainder (mod), e.g. 10 % 3 = 1
- ^                power, e.g. 2 ^ 10
- ( )              parentheses, e.g. (2 + 3) * 4
- 2pi, 2(3 + 4)    implicit multiplication

Plain English
- what is, what's, calculate, compute, solve   (optional, at the start)
- plus, minus, times, multiplied by, divided by
- to the power of, mod, modulo, squared, cubed
- X% of Y, X percent of Y                      e.g. 20% of 50
- square root of, absolute value of, sine of, cosine of,
- tangent of, log of, natural log of           e.g. square root of 16

Functions (trig uses degrees, not radians)
- sqrt  abs  round  exp
- sin  cos  tan  asin  acos  atan
- log (base 10)  ln (natural log)

Constants
- pi, e, ans (your last answer)



- `help`: shows all functions and features
- `history` shows history
- `clear`: clears history
- `quit`: quits the program

## How it works

First thing that happens is that the input is converted into symbols, then parsed by methods, with each method handling a tighter-binding level of the grammar:

```
expression := term (('+' | '-') term)*
term       := unary (('*' | '/' | '%') unary)*
unary      := ('-' | '+') unary | power
power      := primary ('^' unary)?
primary    := number | '(' expression ')' | name | name '(' expression ')'
```

## Limits

- Trig uses degrees
- cant spell out numbers (ex. twelve instead of 12)
- MAKE SURE U USE PARENTHESES IF U WANNA ADD THINGS IN FUNCTIONS (ex. square root of (16 + 9) rahter than square root of 16 + 9)
- answer to 15 sig figs.
- Implicit multiplication from left to right
- Scientific notation like `2e3` is not supported.
- Percentages only work in the form `X% of Y`. alone its modulus.

## Author

Made by Ved Patel (Alloy) for Hack Club.

## Web demo

The [web demo](https://alloyishere.github.io/cakedCalc/) runs the real Java program in the browser using [CheerpJ](https://cheerpj.com/).
