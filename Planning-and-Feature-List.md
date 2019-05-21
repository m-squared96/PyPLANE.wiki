# PyPLANE Planning and Feature List

### Existing Features of DFIELD and PPLANE
#### DFIELD
* Phase plane with limited zoom and editing interactions
* Options for configuring phase plane, including:
    * Orbit directions
    * ODE solver (Euler, RK2, RK4, adaptive step)
    * Delay per point
    * Aesthetics (background, font size)
* Raw text equation input for dependent variable
* Independent variable input
* Parameters
* Axes limits
* Preset configurations using .ini files
* Last update appears to have been in 2014

#### PPLANE
* Phase plane with limited zoom and editing interactions
* Nullcline plots
* Individual trajectories vs time
* Options for configuring phase plane, including:
    * Orbit directions
    * ODE solver (RK4 or Dormand-Prince)
    * Delay per point
    * Aesthetics (background, font size)
* Raw text equation input for two-dimensional systems
* Independent variable input
* Parameters
* Axes limits
* Last update appears to have been in 2005


### Feature List for PyPLANE
#### Priorities
* Equation parser
* System solver:
    * For phase plane vector field
    * For phase space trajectories, given initial conditions
* Nullcline evaluator
* Fixed point classifier
* GUI:
    * Equation system and parameter input
    * Phase space plots
    * Configuration options
* Gallery of staple demonstration examples (e.g., preconfigured systems showing harmonic motion, Hopf bifurcations, chaos, etc.)

#### Desirables
* Formatting of input equations (think Geogebra)