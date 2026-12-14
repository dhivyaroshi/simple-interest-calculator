# Simple Interest Calculator

A simple program that calculates simple interest on a principal amount.

## Formula

Simple Interest (SI) = (P × R × T) / 100

- P = Principal amount
- R = Annual rate of interest (%)
- T = Time period (in years)

Total Amount = P + SI

## Example

| Principal | Rate | Time  | Simple Interest | Total Amount |
|-----------|------|-------|-----------------|--------------|
| 10,000    | 5%   | 2 yrs | 1,000           | 11,000       |

## Sample Code (Python)

    p = float(input("Enter principal: "))
    r = float(input("Enter rate of interest: "))
    t = float(input("Enter time in years: "))
    si = (p * r * t) / 100
    print("Simple Interest =", si)
    print("Total Amount =", p + si)

## How to Run

1. Save the code as interest.py
2. Run: python interest.py