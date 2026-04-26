# Physics Engine

## Reactions

| # | Equation | Delta H |
|---|---|---|
| R1 | CO + 2H2 -> CH3OH | -90.5 kJ/mol |
| R2 | CO2 + 3H2 -> CH3OH + H2O | -49.5 kJ/mol |
| R3 | CO2 + H2 -> CO + H2O | +41.2 kJ/mol |

## Kinetic Models

LHHW (default), Graaf 1988, VBF 1996, Seyfert/BASF, Nestler 2021

## Reactor

Cu/ZnO/Al2O3 catalyst, 10 m3, 50-100 bar, 250-270C optimal, 300C shutdown.
SRK EOS, RK4 ODE, Ergun pressure drop, 3-zone sintering model.
GPU backend: 256 parallel envs, 48x speedup.
