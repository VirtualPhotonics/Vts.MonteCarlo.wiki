### Validation
Validation of Monte Carlo simulation solutions to the radiative transport equation (RTE) can only be performed on simple model problems which have an analytic solution to the RTE.  One example is the bidirectional slab problem.  In our unit tests we execute a Monte Carlo simulation in a slab with bidirectional scattering and compare the results to the analytic solution to this problem.

### Consistency
We have shown that our Monte Carlo results are consistent with MCML (https://omlc.org/software/mc/mcml/).  We compared the MCML executable results with our Monte Carlo release 5.1.0.  Setup:
* Source: point source
* Tissue: two layer with air above n=1.0

  | layer | thickness [mm] | mua/mm | mus/mm | g   | n   |
      ---:|            --: |    --: |    --: | --: | --: |
  |   1   |    0.1         |  2.0   |  20.0  | 0.7 | 1.3 |
  |   2   |   Inf          |  1.0   |  20.0  | 0.9 | 1.4 | 