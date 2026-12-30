# TI-84 Error Codes Guide

An error message on a TI-84 usually points to one specific problem in the entry, the data, the graph settings or the calculator mode. This repository is a short orientation to those messages and to the first checks worth trying before resetting anything.

For the full reference, read the [TI-84 error codes guide](https://freeti84calculator.com/ti-84-error-codes/), which explains 23 common ERR codes in plain English, gives the most likely cause of each one and sets out how to clear it.

## Start with the error screen

Most TI-84 errors offer two choices:

- **1:Quit** leaves the entry and returns to the home screen.
- **2:Goto** moves the cursor to the place the calculator suspects, which is normally the quickest way to inspect a typing mistake.

After quitting, pressing **2nd** followed by **Enter** recalls the previous entry, so it can be corrected rather than typed again from scratch.

## The main families of errors

### Entry and calculation errors

Messages such as `ERR:SYNTAX`, `ERR:DOMAIN`, `ERR:ARGUMENT` and `ERR:DIVIDE BY 0` generally mean the calculator could not evaluate what was entered. Check brackets, the difference between the subtraction key and the negation key, values outside a function's permitted range, and any denominator that might evaluate to zero.

### List, matrix and statistics errors

`ERR:INVALID DIM`, `ERR:DIM MISMATCH`, `ERR:DATA TYPE`, `ERR:STAT` and `ERR:STAT PLOT` usually involve empty lists, lists of different lengths, or data of the wrong type. Open the list editor and confirm that every list used in the calculation exists and contains the expected number of values.

### Graphing errors

`ERR:WINDOW RANGE`, `ERR:SCALE` and `ERR:MODE` point to graph settings rather than the equation itself. Confirm that the minimum values are below the maximum values, that the scale is not zero, and that the selected graphing mode suits the function. Restoring the standard zoom window is a useful first test.

### Solver errors

`ERR:NO SIGN CHG`, `ERR:BAD GUESS`, `ERR:BOUND`, `ERR:TOL NOT MET` and `ERR:ITERATIONS` arise when the solver cannot find a solution from the bounds and starting guess supplied. Widen or reorder the bounds, choose a guess nearer the expected answer, and relax an unnecessarily tight tolerance.

### Memory and system problems

`ERR:MEMORY` means there is not enough free space for the operation; archiving or removing unused items may help. A calculator stuck on a "Validating OS" screen is a separate system problem and should not be treated as an ordinary entry error.

## A sensible order for troubleshooting

1. Note the exact error code before quitting.
2. Use **2:Goto** where it is offered and inspect the highlighted part of the entry.
3. Check the data, mode and graph window relevant to that code.
4. Try the standard graph window for graphing problems.
5. Keep a full reset as a last resort, because clearing RAM removes stored variables, lists and programs.

## Full reference

The complete table, worked causes and individual fixes are in the [TI-84 error codes guide](https://freeti84calculator.com/ti-84-error-codes/).

This is an independent educational resource and is not affiliated with or endorsed by Texas Instruments.
