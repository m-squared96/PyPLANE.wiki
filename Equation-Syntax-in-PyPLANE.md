PyPLANE relies on the SymPy library for processing the equation strings input into the PyPLANE interface. Early on in the development of PyPLANE the decision was made to enforce explicit operator expression in the equation strings, due to confusing/conflicting formulations as SoEs get more complex.

As such, we've written up a short guide for writing equations in PyPLANE.

## In-Scope Variables and Symbols
It is worth mentioning the variables and parameters that can be referenced in the equation strings. Firstly, note that PyPLANE can be used to analyse both one- and two-dimensional SoEs; the number of dimensions in the system affects the independent and dependent variables "available" for reference.

For both one- and two-dimensional systems, the independent variable is time, denoted $t$.

## Mathematical Syntax

## Recognised Functions

## Further Reading
For more detailed instructions and guidance, visit the SymPy docs: https://docs.sympy.org/latest/index.html