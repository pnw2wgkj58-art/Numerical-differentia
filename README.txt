# Numerical Methods — Differentiation Programs

Two standalone Python 3 scripts. No third-party libraries; only the standard
library is used, so both run anywhere with `python3` installed.

| File | What it does |
| --- | --- |
| `richardson_extrapolation.py` | Richardson extrapolation for a first derivative, with the full table and the error against the exact value. |
| `numerical_differentiation.py` | Forward, backward and central difference formulas, their percentage errors, and the error ratio when the step size is halved. |

## Requirements

Python 3.6 or newer. Nothing to install.

## How to run

```bash
python3 richardson_extrapolation.py
python3 numerical_differentiation.py
```

## richardson_extrapolation.py

Estimates the first derivative of

    f(x) = x^cos(x)

at `x = 0.6`, starting from a central difference with `h = 0.1` and halving the
step twice more.

The exact derivative is obtained analytically. Writing `f(x) = exp(cos(x) ln x)`
and applying the chain rule:

    f'(x) = x^cos(x) * ( cos(x)/x - sin(x) * ln(x) )

The table is built in place:

* Column 0 is the plain central difference at `h / 2^n`.
* Every later column is the Richardson step
  `D[n][m] = (4^m * D[n][m-1] - D[n-1][m-1]) / (4^m - 1)`.
  The factor `4^m` is what kills the `h^2` error term of the central difference,
  so each column gains two orders of accuracy over the one before it.

Sample output:

```
Richardson Extrapolation Table
------------------------------------------
     1.08483
     1.08988     1.09156
     1.09115     1.09157     1.09157
------------------------------------------

Best estimate D(2,2) = 1.09157
Exact f'(0.6)       = 1.09157
Relative error            = 0.0000 %
```

The table converges downward and to the right. The diagonal value `D(2,2)` is
the most accurate estimate the program produces and it agrees with the analytic
derivative to five decimal places.

## numerical_differentiation.py

Compares the three basic finite-difference formulas on the polynomial

    f(x) = -0.1x^4 - 0.15x^3 - 0.5x^2 - 0.25x + 1.2

at `x = 0.5`, where the exact derivative is

    f'(x) = -0.4x^3 - 0.45x^2 - 1.0x - 0.25      ->  f'(0.5) = -0.9125

Each formula is run at `h = 0.5` and `h = 0.25`. The percentage error is
`|(exact - approx) / exact| * 100`, and the last block prints
`error(h=0.5) / error(h=0.25)` for each method.

Sample output:

```
True value f'(0.5) = -0.9125

Step size h = 0.5
Method          Approx     Error %
----------------------------------
Forward       -1.45000      58.90%
Backward      -0.55000      39.73%
Central       -1.00000       9.59%

Step size h = 0.25
Method          Approx     Error %
----------------------------------
Forward       -1.15469      26.54%
Backward      -0.71406      21.75%
Central       -0.93438       2.40%

Error ratio when h is halved (error(0.5) / error(0.25)):
Forward       2.22
Backward      1.83
Central       4.00
```

Reading the ratios: halving `h` cuts the forward and backward difference errors
by roughly a factor of 2, which is the expected first-order behaviour, and cuts
the central difference error by a factor of about 4, which is the expected
second-order behaviour. The numbers are not exactly 2 and 4 because at these
step sizes the higher-order truncation terms are still large and round-off has
started to matter.

## Notes

* Both scripts are self-contained and print their results to standard output.
* The function, the point, the step sizes and the number of extrapolation levels
  are plain variables at the top of `main()`, so they can be changed in one place.
* Formatting is fixed-width (`.5f` for values, `.2f` for percentages) so the
  table columns stay aligned in any terminal.
