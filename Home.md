Welcome to the LogAggregator wiki!


# Big Picture


## [Make set of hashes out of log entry text](Make-set-of-hashes-out-of-log-entry-text)

## TODO MinHashing

## TODO LSH

# How MinHash works?


## Variant with many hash functions
The simplest version of the minhash scheme uses k different hash functions, where k is a fixed integer parameter, and represents each set S by the k values of hmin(S) for these k functions.

To estimate J(A,B) using this version of the scheme, let y be the number of hash functions for which hmin(A) = hmin(B), and use y/k as the estimate. This estimate is the average of k different 0-1 random variables, each of which is one when hmin(A) = hmin(B) and zero otherwise, and each of which is an unbiased estimator of J(A,B). Therefore, their average is also an unbiased estimator, and by standard deviation for sums of 0-1 random variables, its expected error is O(1/√k).[3]

Therefore, for any constant ε > 0 there is a constant k = O(1/ε2) such that the expected error of the estimate is at most ε. For example, 400 hashes would be required to estimate J(A,B) with an expected error less than or equal to .05.


Should we use set of hash functions or just one?
https://arxiv.org/pdf/1303.5479v2.pdf