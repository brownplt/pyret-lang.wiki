# Pyret numbers

There are two broad categories of Pyret numbers: precise rational
numbers and “rough” numbers.

☠ Pyret numbers lie strictly on the Real Line. “Higher”
numbers such as complex numbers are treated as matters for libraries. Thus,
taking the sqrt of a negative number raises an exception.

## Precise rationals

Precise rational numbers are the familiar integers and rational
fractions. Integers are represented by sequences of digits with a
possible + or - sign in front of them.

```
1
2
-3
+4
```

It is also possible to
suffix them with a decimal point and any number of 0s.

```
5.0
-6.00
+7.000
```

Rational
numbers are pairs of integers, one for the numerator and the
other for the denominator. They can be represented by the m/n
notation, where m is an integer, and n is a positive integer.

```
2/3
-355/113
```

In addition, rational numbers may also be represented by decimal
notation.

```
1.75
-6.38
```

Note that the m/n representation covers more cases, e.g., 1/5
can be represented as .2 or 0.2 or +0.2, but 1/3 allows no
decimal representation. Thus, a notation like 1.75 can be taken
as a convenient abbreviation of a more general 175/100.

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

(1) Even though JavaScript doubles have a large range
(larger than JavaScript integers) — viz., they can have a max abs
value of
1.7976931348623157e+308 —, they also come with a certain
“granularity” (= 5e-324), which implies that multiplication and
division even on non-edge cases can stumble. E.g.,

```
4.099999 - 2.099999
```
does not quite return 2.

(2) Moreover, even if there were no such practical limitations,
the double notation is not closed under division, e.g., 1 divided
by 3 forces one to retreat to the pair notation 1/3, if one
wished to remain precise.

All this to show that one has to be careful optimizing
non-integral rationals as JavaScript doubles. Integral rationals,
in constrast, hold no such terrors when optimized as JavaScript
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
```

An example roughnum is the result of the sqrt function applied
to the precise rational (and integer) 2: it is
something like ~1.41421356.

Users themselves may employ literal roughnums for useful
irrational numbers, such as π (~3.14159265) or e
(~2.718281828).  A roughnum therefore
serves as a rational approximation, but without any indication
as to what the error tolerance is.

### Roughnums for ±∞, -0, and NaN

In addition to being stand-ins for irrational numbers, roughnums
also exist to represent infinitely large and infinitesimally
small numbers. Division of a positive number (whether precise or
roughnum) by 0 (whether precise or roughnum) yields the
roughnum for positive ∞, represented as ~inf or ~+inf.

There are also two kinds of roughnum for zero.
The plain ~0 is a roughnum roughly equal to zero, but it has a
positive tinge to it. Dividing a positive number by ~0 yields
~+inf. In addition, there is a roughnum ~-0 that is also roughly
zero but definitely negative. Dividing a positive number by ~-0
yields ~-inf.

There is also a distinguished “not a number” roughnum called
“NaN”, which can be used as the result adding ~+inf and ~-inf.

## Comparing numbers

There is a well-defined total ordering of the precise rationals. Given
two precise rationals, the first is either equal to, less than,
or greater than the second: no four ways about it. Thus: 1 = 1;
1 < 2.5; and 1 > 1/2. Related operations that are possible are:
<=, >=, !=, max, min.

In contrast, no such ordering holds for roughnums. A roughnum is
not comparable to another number, whether precise or rough. In
particular, a roughnum is not even comparable to itself. All such
comparisons return false (or raise an exception?).

## Basic algebraic functions

These are: addition (+), subtraction (-), negation (unary -), multiplication (*),  division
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

Thus, sin(1) yields something like ~0.84147.  sin(0) however
yields the integer 0. A roughnum argument always produces a
roughnum answer. sin(~0) gives ~0.
