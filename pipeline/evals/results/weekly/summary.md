# Ranking eval: 63 days x 3 samples

Mean over samples (± standard deviation across samples). Gold labels: `gold.qrels`.

| variant | P(rel=3)@1 | P(rel=2)@1 | RR(rel=2) | nDCG@5 | model calls/day |
|---|---|---|---|---|---|
| legacy | 0.381 ± 0.027 | 0.741 ± 0.046 | 0.825 ± 0.028 | 0.773 ± 0.008 | 1.0 |
| +cluster | 0.365 ± 0.000 | 0.746 ± 0.055 | 0.829 ± 0.032 | 0.774 ± 0.013 | 1.0 |
| +permutations | 0.376 ± 0.009 | 0.735 ± 0.033 | 0.817 ± 0.020 | 0.767 ± 0.008 | 2.0 |
| +expected-value | 0.439 ± 0.040 | 0.810 ± 0.000 | 0.870 ± 0.001 | 0.800 ± 0.010 | 1.0 |
| +novelty | 0.365 ± 0.027 | 0.735 ± 0.037 | 0.823 ± 0.024 | 0.769 ± 0.007 | 1.0 |
| all | 0.381 ± 0.016 | 0.772 ± 0.018 | 0.845 ± 0.014 | 0.758 ± 0.008 | 2.0 |
