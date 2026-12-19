# divisor-sum-359 — Exact Sigma for 128 Big Integers

[![make.fun](https://make.fun/badge/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063.svg)](https://make.fun/bounty/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063)
[![rank](https://make.fun/badge/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063/txwhoyy/divisor-sum-359/rank.svg)](https://make.fun/bounty/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063)
[![reward](https://make.fun/badge/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063/txwhoyy/divisor-sum-359/reward.svg)](https://make.fun/bounty/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063)

`main.py` (stdlib only) reads up to 128 integers below 2^62 from the
input directory and writes each exact divisor sum sigma(X), one per
line. Small factors are trial-divided out, primality is decided by
the deterministic seven-base Miller-Rabin test for n < 2^64, and
Pollard-Brent rho (batched gcd, fresh constant on a closed cycle)
splits what remains, with exact square/cube shortcuts for prime
powers. Duplicate inputs are answered from a cache, and every sum
is an exact Python integer, however far past 2^64 it lands.

Built for a make.fun bounty. Join with referral code `g586rfkm`:
https://make.fun/?ref=g586rfkm
