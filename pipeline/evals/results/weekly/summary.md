# Ranking eval: 57 days x 3 samples

Mean over samples (± standard deviation across samples). Gold labels: `gold.qrels`.

| variant | P(rel=3)@1 | P(rel=2)@1 | RR(rel=2) | nDCG@5 | model calls/day |
|---|---|---|---|---|---|
| legacy | 0.398 ± 0.037 | 0.731 ± 0.051 | 0.815 ± 0.031 | 0.772 ± 0.007 | 1.0 |
| +cluster | 0.380 ± 0.010 | 0.737 ± 0.061 | 0.820 ± 0.036 | 0.772 ± 0.014 | 1.0 |
| +permutations | 0.392 ± 0.020 | 0.731 ± 0.027 | 0.811 ± 0.017 | 0.765 ± 0.007 | 2.0 |
| +expected-value | 0.456 ± 0.063 | 0.807 ± 0.000 | 0.865 ± 0.001 | 0.798 ± 0.009 | 1.0 |
| +novelty | 0.380 ± 0.037 | 0.725 ± 0.041 | 0.813 ± 0.027 | 0.768 ± 0.006 | 1.0 |
| all | 0.392 ± 0.020 | 0.766 ± 0.020 | 0.840 ± 0.012 | 0.757 ± 0.010 | 2.0 |
