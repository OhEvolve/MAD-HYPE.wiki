# Package `madhype`

This package provides basic functionality for running MAD-HYPE and ALPHABETR on simulated and real experimental data.

The following subpackages are included:
  * `simulation`
  * `analysis`
  * `postprocessing`

The following modules are included:
  * `defaults`

The following functions are included:
  * `run(...)`
  * `simulate_run(...)`
  * `madhype_solve(...)`
    * Note: this convenience function is equivalent to calling `analysis.madhype.solve(...)`.
  * `alphabetr_solve(...)`
    * Note: this convenience function is equivalent to calling `analysis.alphabetr.solve(...)`.