# PyPLANE Meeting Notes

## Project Meeting 25 May 2019

### Main subject: PyPlane Features
* Equation solver:
    * simple enough, just pass string to Sympy parser
* System solver:
    * solving systems should be simple enough conceptually
    * SystemOfEquations class with a "solve" methods
    * arbitrary number of equations?
* Nullcline handler
    * can work with nullcline symbolically (Sympy)
    * for plotting, may need to turn them into functions
* Fixed point classifier
    * evaluate fixed points using nullcline intersections
    * classification - linearise, classify using eigenvalues