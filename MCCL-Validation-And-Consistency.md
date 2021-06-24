### Validation
Validation of Monte Carlo simulation solutions to the radiative transport equation (RTE) can only be performed on simple model problems which have an analytic solution to the RTE.  One example is the bidirectional slab problem.  In our unit tests we execute a Monte Carlo simulation in a slab with bidirectional scattering and compare the results to the analytic solution to this problem.

### Consistency
We have shown that our Monte Carlo results are consistent with MCML (https://omlc.org/software/mc/mcml/).  We compared the MCML executable results with our MCCL release 5.1.0.  Setup:
* Source: point source launched with N=1e6 photons
* Tissue: two layer with air above n=1.0

| layer | thickness [mm] | $\alpha$<sub>a</sub>/mm | $\mu$<sub>s</sub>/mm | g    | n    |
|   --- |           --- |   --- |   --- | --- | --- |
|   1   |    0.1         |  2.0   |  20.0  | 0.7  | 1.3  |
|   2   |   Inf          |  1.0   |  20.0  | 0.9  | 1.4  | 



| name  | greek    |
|-------|----------|
| alpha | $\alpha$ |
| beta  | $\beta$  |
| gamma | $\gamma$ |
| delta | $\delta$ |

* Detectors: Total specular, total diffuse reflectance, total absorbed energy, total diffuse transmittance, reflectance vs rho, and absorbed energy vs rho and z
* MCNP utilizes Russian Roulette (RR) with threshold 0.0001.  We performed the MCCL simulations with and without RR. 

| tally |  MCML | MCCL wo RR +/- 1sigma | MCCL w RR |
| ---   |  ---  |   ---           | --- |
| specular reflectance | 0.0170 | 0.0168 | 0.0171 |
| total diffuse reflectance | 0.1050 | 0.1046 +/- 0.0002 | 0.1049 +/- 0.0002 |
| total absorbed energy | 0.8780 | 0.8786 +/- 0.0002 | 0.8780 +/- 0.0002 |
| total diffuse transmittance | 0.0 | 0.0 | 0.0 | 