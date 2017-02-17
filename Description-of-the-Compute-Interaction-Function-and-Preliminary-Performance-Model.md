see attached pdf [here](https://github.com/STEllAR-GROUP/octotiger/wiki/octotigerCoeffs.pdf).

The folowing text is somewhat outdated, but may still be useful:

# What does it do?
* It prepares the calculation of the gravitational potential and the angular momentum correction for the gravitational potential. To that end, it all partial sums of formula (10). Because (10) has to be evaluated for every child of the current cell, it makes sense to precompute all terms that are independent from X (center of child cell). Therefore, this function basically computes the coefficients for the potential formula, which is then used in compute_exansion to calculate the actual potential.
* The algorithm is different for monopole-monopole interactions compared to multipole-multipole interaction. This only covers the multipole-multipole interactions.
* To calculate the potential, a multipole expansion is evaluated (which basically is a taylor series)
* Because the potential calculation formula consists of many partial sums (written in a condensed way using Einstein's sum notation) that are repeated, Dominic's approach first calculates all repeated partial sums (in taylor.hpp)
* Then the partial sums are used to calculate the actual potential

# Approach to vectorization
* The whole algorithm has the same control flow independent from the input data
* Therefore it can be vectorized by doing the potential calculation for many multipoles at the same time
* Basically, every scalar variable is simply replaced by a vector variable

# What complicates things
* The use of Einstein's sum notation (because I didn't know about it; itself not that complicated, see Wikipedia)
* The Kronecker Deltas in the gradient terms, as they lead to many different partial sum terms that are added only for some of the multi-index values

# Partial sums for potential evaluation
* The multipole expansion consists of taylor expansions for degree 0 to 4
* The partial sums that occur in the potential formula are stored in the data vector of the taylor series object
* The reason for storing the partial sums, instead of directly summing them up, is that many of the are repeated in the potential formula
* The data vector stores the partial sums in order of the degree of the gradients of g: D0, D1, ..., D4
* Notice that only different partial sums are stored (else this scheme wouldn't be beneficial at all), e.g. consider the case D2:
    * The first term is repeated for all combinations of i and j
    * The second term is only added for all cases where i == j, or more concrete: 0 == 0, 1 == 1, 2 == 2 (3D problem)
    * Because there are 3 * 3 combinations, D2 theoretically requires 9 storage locations in the data vector. However, because the values are symmetric for different indices, actually only 6 values are stored.
