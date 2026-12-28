# Ranking eval: 70 days x 3 samples

Mean over samples (± standard deviation across samples). Gold labels: `gold.qrels`.

| variant | P(rel=3)@1 | P(rel=2)@1 | RR(rel=2) | nDCG@5 | model calls/day |
|---|---|---|---|---|---|
| legacy | 0.343 ± 0.025 | 0.710 ± 0.041 | 0.800 ± 0.025 | 0.776 ± 0.010 | 1.0 |
| +cluster | 0.329 ± 0.000 | 0.714 ± 0.049 | 0.803 ± 0.029 | 0.777 ± 0.011 | 1.0 |
| +permutations | 0.352 ± 0.008 | 0.719 ± 0.030 | 0.799 ± 0.020 | 0.773 ± 0.007 | 2.0 |
| +expected-value | 0.395 ± 0.036 | 0.776 ± 0.008 | 0.843 ± 0.003 | 0.800 ± 0.012 | 1.0 |
| +novelty | 0.329 ± 0.025 | 0.705 ± 0.033 | 0.798 ± 0.022 | 0.773 ± 0.010 | 1.0 |
| all | 0.357 ± 0.014 | 0.752 ± 0.016 | 0.825 ± 0.013 | 0.765 ± 0.008 | 2.0 |
