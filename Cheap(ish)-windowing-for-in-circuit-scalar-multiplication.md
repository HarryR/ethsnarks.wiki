Both the double-and-add and Montgomery ladder methods of scalar multiplication perform the same three steps for every bit of the scalar. When the point being multiplied is fixed or pre-determined its powers can be pre-computed, this removes the doubling step making it 50% cheaper, then all that's needed is the addition of that point to the sum depending on the bit of the scalar.

In a zkSNARK circuit the addition step is performed for every bit of the scalar, then the result is conditionally replaced with the sum if the bit is `1`. This still requires one addition operation per bit of the scalar, and a conditional swap for the result.

Windowing reduces the number of addition operations, for every N bits (where N is the window size) one of a few pre-computed points is chosen to be added to the sum. The greater the window size the bigger the saving, assuming the the cost of selecting the point within the window is cheaper than `2^N` addition operations. However, the cost within a zkSNARK circuit is very different, where operations on prime fields are as cheap as any operation on a normal CPU, the windowing operation becomes prohibitively expensive. 

What we need is a cheap windowing operation which works within a zkSNARK circuit. If addition costs 8 constraints then anything which costs less than 8 constraints which selects the correct point to add is a net gain. The method I'm proposing costs 5 constraints to select one of 4 points in a 2 bit window. This saves 3 constraints versus two  additions, and avoids the cost of the extra selector.

What does this selector look like:

Where `w` is the two bit window, where `b` and `a` are the coefficients 

Where `d` is the discriminant for when both bits are zero.

```
(a_0 + (a_1 * w[0]) + (a_2 * w[1])) * d = X
(b_0 + (b_1 * w[0]) + (b_2 * w[1])) * d = Y - 1
```

With the correct values for the coefficients `a` and `b`, any combination of two bits will produce the correct outputs for `X` and `Y - 1`

Without the discriminant `d` this only works when both bits aren't zero, e.g. `0,1`, `1,0` or `1,1`, but `0,0` is impossible. The special case where both bits are zero means that the addition operation should result in the same value as before. The algorithm above allows the point `0,1` to be selected in the case when both bits are zero - making the addition a null-operation resulting in the same point.

The 5 constraints required for this selector are:

 * ZeroP constraint:
   * `F * E = E` - Ensure that `1/E * E = E`
   * `d * d = d` - Ensures `d` is either zero or one
   * `E * (1-d) = d` - Ensure that `d` is `0` if `E` is `0` or `d` is `1` if `E` is non-zero
 * Selectors for `X` and `Y` points 
   * `(a_0 + (a_1 * w[0]) + (a_2 * w[1])) * d = X`
   * `(b_0 + (b_1 * w[0]) + (b_2 * w[1])) * d = Y - 1`

Where the auxiliary variable supplied by the witness is:

 * `F = 1 / E`

Where:

 * `E` is the sum of bits `w[0] + w[1]`.

This scheme also partially works for a 3 bit window, but requires a discriminant for when the MSB is set but the lower two bits aren't. That isn't very useful...

Given that the windowing cost is 5 constraints, and addition with a fixed base is 8 constraints (where `Z=1`), this saves 2 constraints. If the cost of the selector is zero, then for 253 bits of scalar value it would require 2024 constraints, but with a 2 bit window and a 5 bit selector it would require 1651 constraints which is approximately a 20% saving. So, if a large circuit which took 10 minutes to solve which consists entirely of scalar multiplications, would only take 8 minutes.

But, how do we find the coefficients for the polynomials which will, for any two bits and the discriminant, give the correct answers for the X and Y coordinates of the point which will be added?

--------------------

## Z3 Solver

With the form of a polynomial we can use a CAS to determine the coefficients for a matrix of the inputs permutation which will result in the desired output.

