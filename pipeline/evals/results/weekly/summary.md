# Ranking eval: 50 days x 3 samples

Mean over samples (± standard deviation across samples). Gold labels: `gold.qrels`.

| variant | P(rel=3)@1 | P(rel=2)@1 | RR(rel=2) | nDCG@5 | model calls/day |
|---|---|---|---|---|---|
| legacy | 0.413 ± 0.042 | 0.787 ± 0.064 | 0.850 ± 0.038 | 0.787 ± 0.009 | 1.0 |
| +cluster | 0.393 ± 0.012 | 0.793 ± 0.076 | 0.856 ± 0.043 | 0.786 ± 0.018 | 1.0 |
| +permutations | 0.407 ± 0.023 | 0.760 ± 0.020 | 0.838 ± 0.014 | 0.781 ± 0.003 | 2.0 |
| +expected-value | 0.453 ± 0.050 | 0.853 ± 0.023 | 0.894 ± 0.009 | 0.806 ± 0.010 | 1.0 |
| +novelty | 0.393 ± 0.042 | 0.773 ± 0.058 | 0.844 ± 0.035 | 0.781 ± 0.007 | 1.0 |
| all | 0.407 ± 0.023 | 0.800 ± 0.020 | 0.869 ± 0.007 | 0.775 ± 0.007 | 2.0 |
