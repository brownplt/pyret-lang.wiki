# Pyret numbers

There are two broad categories of Pyret numbers: precise rational
numbers and “rough” numbers.

☠ Pyret numbers lie strictly on the Real Line. “Higher”
numbers such as complex numbers are treated as matters for libraries. Thus,
taking the sqrt of a negative number raises an exception.

## Precise rationals

Precise rational numbers are the familiar integers and rational
fractions. Integers are represented by sequences of digits with a
possible - sign in front of them.

```
1
2
-3
````

It is also possible to
suffix them with a decimal point and any number of 0s.

```
5.0
-6.00
````

Rational
numbers are pairs of integers, one for the numerator and the
other for the denominator. They can be represented by the m/n
notation, where m is an integer, and n is a positive integer.

```
2/3
-355/113
````

In addition, rational numbers may also be represented by decimal
notation.

```
1.75
-6.38
````

Note that the m/n representation covers more cases, e.g., 1/5
can be represented as .2 or 0.2, but 1/3 allows no
decimal representation. Thus, a notation like 1.75 can be taken
as a convenient abbreviation of a more general 7/4. This is the
rationale for Pyret storing all rational numbers in m/n format,
even if the user is allowed to specify them with decimal
notation.

Sufficiently small precise integers directly translate to
JavaScript numbers, which have a well-defined range, viz., from
-(2⁵³-1) to 2⁵³-1.  For integers outside this range, a “bignum”
implementation is used. However, this happens “under the hood”,
and the user does not have to do any explicit housekeeping.
Bignum calculations will, however, take longer: or, put another
way, smaller nums are optimized.

☠ At least some non-integral rationals could also potentially
exploit being directly represented as JavaScript doubles, rather
than as pairs of integers (possibly bignums). However, there are
two caveats:

1. Even though JavaScript doubles have a large range
(larger than JavaScript integers) — viz., they can have a max abs
value of
1.7976931348623157e+308 —, they also come with a certain
“granularity” (= 5e-324), which implies that multiplication and
division even on non-edge cases can stumble. E.g.,

```
4.099999 - 2.099999
````
does not quite return 2.

2. Moreover, even if there were no such practical limitations,
the double notation is not closed under division, e.g., 1 divided
by 3 forces one to retreat to the pair notation 1/3, if one
wished to remain precise.

All this to show that one has to be careful optimizing
non-integral rationals as JavaScript doubles. Integral rationals,
in contrast, hold no such terrors when optimized as JavaScript
integers.

## Roughnums

Going beyond arithmetic operations,
precise rationals are not closed under algebraic or trigonometric
operations, which can generate irrational numbers.
For this reason, Pyret offers rough numbers,
roughnums for short. Except for edge values we’ll describe
below, roughnums use the same representations
described above for integers and decimal rationals, with a
~ as a prefixed sigil.

```
~1
~2.5
~-3.33
````

An example roughnum is the result of the sqrt function applied
to the precise rational (and integer) 2: it is
~1.4142135623730951.

Users themselves may employ literal roughnums for useful
irrational numbers, such as π
(~3.141592653589793) or e
(~2.718281828459045).  A roughnum therefore
serves as a rational approximation, but without any indication
as to what the error tolerance is.

### ☠ Roughnums for ±∞, ±0, and NaN

It is possible to envisage roughnums that correspond to
JavaScript’s ±∞, ±0, and NaN. However, after consideration, these
were rejected.

Operations that produce ∞ in JavaScript will simply raise error
in Pyret. Thus dividing 1 by 0 raises an error.

Similarly, modulo with a second argument of 0, which produces NaN
in JavaScript, in Pyret raises an error.

## Comparing numbers

There is a well-defined total ordering of the precise rationals. Given
two precise rationals, the first is either equal to, less than,
or greater than the second: no four ways about it. Thus: 1 = 1;
1 < 2.5; and 1 > 1/2. Related operations that are possible are:
<=, >=, !=, max, min.

Precise rationals cannot be compared against roughnums. Attempts
to do so will throw error.

Roughnums cannot be compared for equality with each other.
Attempts to do so will throw error.

Roughnums can be compared for < and >. It is possible to retrieve
a kind of equality predicate by checking that two roughnums are
neither < nor > than each other: but that is the user’s
prerogative and risk.

### within, error, and relative error

Numbers and objects containing numbers can do fuzzy number
equality via a handful of `within` functions. As a representative
example, `within(err)` produces a predicate that compares the
numbers in the corresponding positions inside its two arguments,
and pronounces them equal within `err` if their difference is
less than `err`.

```
within(0.11)(2, 2.1) is true
````

The 0.11 here is an absolute error: the predicate checks that 2
and 2.1 are indeed within 0.11 of each other.

The variant `within-rel`
takes a relative error:

```
within-rel(0.1)(200, 210) is true
````

This checks that 200 and 201 are within 0.1 (i.e., 10%) of each
other. The fraction is calculated relative to the difference of
the two arguments, so the relative error of 0.1 corresponds here
to an absolute error of 0.1 * ave(200, 210) = 20.5.

Two other variants are `within-now` and `within-rel-now`. These
check that the arguments satisfy the approximation at least at
the time of
the call, and not necessarily in perpetuity.

## Basic algebraic functions

These are: addition (+), subtraction (-), negation (unary -),
multiplication (*),  division
(/), floor,  ceiling, round, abs.

The result is guaranteed to be a precise rational if the
arguments are precise rationals. If at least one of the arguments
is rough, the result is rough. Thus, a possible way to get the
roughnum equivalent of a precise rational is to add it to ~0.

Debatable: the result of floor, ceiling, round on a roughnum
should be a precise integer? Probably not. (Consider
floor(~2.5e9), which is easier to stomach as ~2.5e9 rather than
2.5e9.)

## Other algebraic functions and transcendental functions

Functions such as sqrt, log, exp, expt, sin, cos, tan, asin,
acos, atan often lead to irrational answers despite being
supplied rational arguments. For these, except for extremely
special cases, the Pyret result will be a roughnum.

Thus, sin(1) yields ~0.8414709848078965. sin(0) however
yields the integer 0. A roughnum argument always produces a
roughnum answer. sin(~0) gives ~0.

## Type Predicates

* isSchemeNumber: returns true for numbers, whether
native JS nums or  “boxed” representations, including roughnums.
Name is misleading and perhaps must be changed. These are not
really analogues of Scheme numbers, as the tower and notions of
exactness are gone.

* isRational: returns true for non-roughnums, viz., native num,
integer, rational.

* isReal: returns true for all numbers, including NaN and
±Infinity.

* isExact: returns true for non-roughnums. (Same as isRational,
which is a better name in this context.)

* isExactInteger: returns true for (non-rough?) numbers that are integral.

* isInteger: returns true for (non-rough?) numbers that are
integral. Same as isExactInteger, and is a better name.

* isRoughnum: returns true for roughnums only.

* isPositive, isNegative, isNonPositive, isNonNegative: works on
all numbers (incl roughnums) with the appropriate meaning. All return false for
NaN.

## Casting operations

* toRational: removes roughness.

* toRoughnum: adds it.

* toExact: removes roughness. Same as toRational.

* toFixnum: (Better name needed? toJSnumber?)  Returns the closest equivalent JS number.

(Is toInteger needed, or will the trio of round/floor/ceiling
suffice?)

## Code

In the ‘pyret-lang’ branch named ‘roughnum’. Files changed
include the library file from Danny Yoo,
`lib/js-numbers/src/js-numbers.js`,
with roughnum code added and all the floatpoint, complex and
inexactness code excised.

The test suites are `test-roughnum.arr` and `test-within.arr`.
