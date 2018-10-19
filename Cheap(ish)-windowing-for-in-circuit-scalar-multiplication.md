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

The following code solves these:

```python
import sys
from math import log2, ceil
from os import urandom
from random import randint
from ethsnarks.field import SNARK_SCALAR_FIELD, FQ
from ethsnarks.jubjub import Point
from z3 import *

prime = SNARK_SCALAR_FIELD

N = 4

p = []
for _ in range(0, N):
	#x = randint(1, prime-1)
	#y = randint(1, prime-1)
	point = Point.from_hash(urandom(32))
	p.append((point.x.n, point.y.n))

p[0] = (0, 1)

S = Solver()

coefficients_A = []
for _ in range(0, N+1):
	x = Int('a' + str(_))
	S.add(x > 0, x < prime)
	coefficients_A.append( x )

coefficients_B = []
for _ in range(0, N+1):
	x = Int('b' + str(_))
	S.add(x > 0, x < prime)
	coefficients_B.append( x )

nbits = ceil(log2(N))

B = 1

for i in range(0, N):
	bits = [int(_) for _ in bin(i)[2:].rjust(nbits, '0')]
	summed_bits = sum(bits)	

	# Y = 0 if both bits are zero, otherwise 1
	summed_inv = (1 / FQ(summed_bits, prime)).n
	Y = (summed_bits * summed_inv) % prime
	#S.add( (summed_bits * summed_inv) % prime == Y )
	S.add( summed_bits * (1 - Y) == 0 )
	S.add( (Y * Y) % prime == Y )

	print(bits)

	sumargs_A = []
	for j, b in enumerate(bits):
		sumargs_A.append( (coefficients_A[j] * b) )
	sumargs_A.append(coefficients_A[j+1])

	sumargs_B = []
	for j, b in enumerate(bits):
		sumargs_B.append( (coefficients_B[j] * b) )		
	sumargs_B.append(coefficients_B[j+1])

	Ax = Sum(sumargs_A) % prime
	Cx = p[i][0]
	Bx = Y
	S.add( (Ax * Bx) % prime == Cx )

	Ay = Sum(sumargs_B) % prime
	Cy = p[i][1]
	By = Y
	S.add( (Ay * By) % prime == Cy - 1 )


print(S.check(), N)
try:		
	model = S.model()
except Z3Exception:
	sys.exit(1)

print(model)


for i in range(0, N):
	bits = [int(_) for _ in bin(i)[2:].rjust(nbits, '0')]

	# Y = 0 if both bits are zero, otherwise 1
	summed_bits = sum(bits)
	summed_inv = (1 / FQ(summed_bits, prime)).n
	Y = (summed_bits * summed_inv) % prime

	summed_A = 0
	for j, b in enumerate(bits):
		summed_A += b * int(str(model[coefficients_A[j]]))
	summed_A += int(str(model[coefficients_A[j+1]]))
	summed_A = summed_A % prime

	summed_B = 0
	for j, b in enumerate(bits):
		summed_B += b * int(str(model[coefficients_B[j]]))
	summed_B += int(str(model[coefficients_B[j+1]]))
	summed_B = summed_B % prime

	x = (summed_A * Y)
	print('x', bits, p[i][0], x)

	y = (summed_B * Y)
	print('y', bits, p[i][1], y)

	#assert p[i][0] == x
	assert p[i][1] == y + 1
	print()
```

Example output:

```
[0, 0]
[0, 1]
[1, 0]
[1, 1]
sat 4
[b4 = 1,
 a2 = 12133526897871314414900132156276065474650631882535962374699208042801943629283,
 a1 = 7108699933632461556662768564068183663118218467650550335708313448818586587073,
 b2 = 8135945943538874927522950314224737579241200559272599753592092789772142390764,
 b0 = 7589827843029805311213865167336787250176921037431642559030759723347143875389,
 a0 = 21861105062899233095285348790799068562895140480770530148820411544414300272418,
 b3 = 1,
 b1 = 1454260017886119462554148717610724128336686411321386453650036167775330009925,
 a3 = 1,
 a4 = 1]
x [0, 0] 0 0
y [0, 0] 1 0

x [0, 1] 19242226831503775971562900720344249137768850350186512710407521491620530216356 19242226831503775971562900720344249137768850350186512710407521491620530216356
y [0, 1] 9590205961424994390077099031835461707577886970593986207242128957547472400690 9590205961424994390077099031835461707577886970593986207242128957547472400689

x [1, 0] 12106389088931272287939075201817858948997407962890458179821415400640435406084 12106389088931272287939075201817858948997407962890458179821415400640435406084
y [1, 0] 15725773786568680238736815481561524829418121596704242312622852513119286266154 15725773786568680238736815481561524829418121596704242312622852513119286266153

x [1, 1] 19215089022563733844601843765886042612115626430541008515529728849459021993157 19215089022563733844601843765886042612115626430541008515529728849459021993157
y [1, 1] 17180033804454799701290964199172248957754808008025628766272888680894616276079 17180033804454799701290964199172248957754808008025628766272888680894616276078
```