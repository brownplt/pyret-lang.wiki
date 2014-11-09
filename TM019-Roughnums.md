# Pyret numbers

There are two broad categories of Pyret numbers: precise rational
numbers and “rough” numbers.

## Precise rationals

Precise rational numbers are the familiar integers and rational
fractions. Integers are represented by sequences of digits with a
possible `+` or `-` sign in front of them.

```
1
2
-3
+4
```

It is also possible to
suffix them with a decimal point and any number of `0`s.

```
5.0
-6.00
+7.000
```

Rational
numbers are pairs of integers, one for the numerator and the
other for the denominator. They can be represented by the `m/n`
notation, where `m` is an integer, and `n` is a positive integer.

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

Note that the `m/n` representation covers more cases, e.g., 1/5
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

/1/ Even though JavaScript doubles have a large range
(larger than JavaScript integers) — viz., they can have a max abs
value of
1.7976931348623157e+308 —, they also come with a certain
“granularity” (= 5e-324), which implies that multiplication and
division even on non-edge cases can be stumble. E.g.,

```
4.099999 - 2.099999
```
does not quite return 2.

/2/ Moreover, even if there were no such practical limitations,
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
`~` as a prefixed sigil.

```
~1
~2.5
~-3.33
```

An example roughnum is the result of the `sqrt` function applied
to the precise rational (and integer) 2: it should return
something like ~1.41421356.

Users themselves may employ literal roughnums for useful
irrational numbers, such as `π` (~3.14159265) or `e`
(~2.718281828).  A roughnum therefore
serves as a rational approximation, but without any indication
as to what the error tolerance is.

### Roughnums for ±∞, -0, and NaN

In addition to being stand-ins for irrational numbers, roughnums
also exist to represent infinitely large and infinitesimally
small numbers. Division of a positive number (whether precise or
roughnum) by 0 (whether precise or roughnum) yields the
roughnum for positive ∞, represented as `~inf` or `~+inf`.

There are also two kinds of roughnum 0. The roughnum `~-0` is a
number that is roughly 0 but definitely negative. Division of a
positive number (precise or rough) by
`~-0` yields negative ∞, represented as `~-inf`. (Of course there
is also a plain roughnum `~0`, which contrasts with `~-0` in
having a positive, rather than a negative, tinge to it.)

There is also a distinguished “not a number” roughnum called
“NaN”, which can be used as the result of operations such as
`~inf + ~-inf`.

## Other types of numbers

☠ Pyret numbers lie strictly on the Real Line. “Higher”
numbers such as complex numbers are treated as matters for libraries. Thus,
taking the `sqrt` of a negative number raises an exception.
