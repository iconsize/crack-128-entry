# Crack 128 Big Numbers

Python program that reads up to 128 integers (each below 2^62) from the
single file in `/input` and writes their prime factors, in non-decreasing
order, one line per integer, to the matching file in `/output`.

Method: trial division by the primes below 1000, deterministic
Miller-Rabin for 64-bit integers, a perfect-square shortcut, and Brent's
variant of Pollard's rho with batched gcd for the remaining composites.
Duplicate inputs are answered from a cache.
