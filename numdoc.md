# Numbers

## Types of Numbers

There are two types of numbers in Pyret: exact rationals and
roughnums.

Literal exact rationals can be integers,  fractions represented
with a solidus, or decimals. In the following, the numerals on
the same line denote the same Pyret number.

```
42 +42
-42
22/7
-22/7
2.718281828 +2.718281828
-2.718281828
1/2 0.5
````

Exact numbers are of arbitrary precision.

Literal roughnums are represented with a leading tilde. They are
either integers or decimals, with an optional exponent.

```
~42 ~+42
~-42
~2.718281828 ~+2.718281828
~-2.718281828
~6.022e23 ~+6.022e23 ~6.022e+23 ~+6.022e+23
~-6.022e23 ~-6.022e+23
~-6.022e-23
````

Roughnums cannot be made arbitrarily precise. The absolute value
ranges between ~0 and
1.7976931348623157e+308 (JS’s Number.MAX‗VALUE) with a
granularity of 5e-324 (JS’s Number.MIN‗VALUE).

## Number Functions

☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠

```
num-equal :: (n1 :: Number, n2 :: Number) -> Boolean
````

If both arguments are exact, returns a boolean.
If either argument is roughnum, raises an exception.

```
check:
  num-equal(2, 2) is true
  num-equal(2, 3) is false
  num-equal(1/2, 0.5) is true
  num-equal(1 / 2, 0.5) is true
  num-equal(1/3, 0.33) is false
  num-equal(1/3, ~0.33)
    raises "roughnums cannot be compared for equality"
end
````

☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠

```
num-max :: (n1 :: Number, n2 :: Number) -> Number
````

Returns the larger of the two arguments.

```
check:
  num-max(1, 2) is 2
  num-max(2, ~3) is ~3
  num-max(4, ~4) is ~4
  num-max(~4, 4) is 4
end
````

☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠

```
num-min :: (n1 :: Number, n2 :: Number) -> Number
````

Returns the smaller of the two arguments.

```
check:
  num-min(1, 2) is 1
  num-min(2, ~3) is 2
  num-min(4, ~4) is ~4
  num-min(~4, 4) is 4
end
````

☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠

```
num-abs :: (n :: Number) -> Number
````

Returns the absolute value of the argument. The result is exact only if the argument is.

```
check:
  num-abs(2) is 2
  num-abs(-2.1) is 2.1
  num-abs(~2) is ~2
  num-abs(~-2.1) is ~2.1
end
````

☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠

```
num-sin :: (n :: Number) -> Number
````

Returns the sine of the argument  as a roughnum. If the argument is exact 0, the result is exact 0 too.

```
check:
  num-sin(0) is 0
  num-sin(1) is%(within(0.01)) 0.84
end
````

☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠

```
num-cos :: (n :: Number) -> Number
````

Returns the cosine of the argument  as a roughnum. If
the argument is exact 0, the result is exact 1.

```
check:
  num-cos(0) is 1
  num-cos(1) is%(within(0.01)) 0.54
end
````
☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠

```
num-tan :: (n :: Number) -> Number
````

Returns the tangent of the argument as a roughnum. However, if
the argument is exact 0, the result is exact 1.

```
check:
  num-tan(0) is 0
  num-tan(1) is%(within(0.01)) 1.56
end
````

☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠

```
num-asin :: (n :: Number) -> Number
````

Returns the arc sine of the argument as a roughnum. However, if
the argument is exact 0, the result is exact 0.

```
check:
  num-asin(0) is 0
  num-asin(0.84) is%(within(0.01)) 1
end
````

☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠

```
num-acos :: (n :: Number) -> Number
````

Returns the arc cosine of the argument as a roughnum. However, if
the argumet is exact 1, the result is exact 0.

```
check:
  num-acos(1) is 0
  num-acos(0.54) is%(within(0.01)) 1
end
````

☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠

```
num-atan :: (n :: Number) -> Number
````

Returns the arc tangent of the argument as a roughnum. However, if
the argumet is exact 0, the result is exact 0.

```
check:
  num-atan(0) is 0
  num-atan(1.56) is%(within(0.01)) 1
end
````

☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠

```
num-modulo :: (n1 :: Number, n2 :: Number) -> Number
````

Returns the modulo of `n1` w.r.t. `n2`.

```
check:
  num-modulo(5, 2) is 1
  num-modulo(-5, 2) is 1
  num-modulo(-5, -2) is -1
end
````

☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠

```
num-truncate :: (n :: Number) -> Number
````

Returns an integer part of `n`.

```
check:
  num-truncate(3.14) is 3
  num-truncate(-3.14) is -3
  num-truncate(~3.14) is ~3
  num-truncate(~-3.14) is ~-3
end
````

☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠

```
num-sqrt :: (n :: Number) -> Number
````

Returns the square root  If the argument is exact and perfect
square, the result is exact.

```
check:
  num-sqrt(4) is 2
  num-sqrt(5) is%(within(0.001)) ~2.236
  num-sqrt(~4) is ~2
  num-sqrt(~5) is%(within(0.001)) ~2.236
  num-sqrt(0.04) is 1/5
end
````

☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠

```
num-sqr :: (n :: Number) -> Number
````

Returns the square.

```
check:
  num-sqr(4) is 16
  num-sqr(5) is 25
  num-sqr(~4) is ~16
  num-sqr(~5) is ~25
  num-sqr(0.04) is 1/625
end
````

☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠

```
num-ceiling :: (n :: Number) -> Number
````

Returns the smallest integer greater than or equal to `n`.
The result is exact only if
the argument is.

```
check:
  num-ceiling(4.2) is 5
  num-ceiling(-4.2) is -4
end
````

☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠

```
num-floor :: (n :: Number) -> Number
````

Returns the largest integer less than or equal to `n`.
The result is exact only if
the argument is.

```
check:
  num-floor(4.2) is 4
  num-floor(-4.2) is -5
end
````

☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠

```
num-round :: (n :: Number) -> Number
````

Returns the closest integer to `n`. The result is exact only if
the argument is.

```
check:
  num-round(4.2) is 4
  num-round(4.8) is 5
  num-round(-4.2) is -4
  num-round(-4.8) is -5
end
````

☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠

```
num-log :: (n :: Number) -> Number
````

Returns the natural logarithm of `n`, as a roughnum. However, if `n` is exact 1, the
result is exact 0. If `n` is non-positive, an exception is
raised.

```
check:
  num-log(1) is 0
  num-log(0) raises “but got”
  num-log(-1) raises “but got”
  num-log(2.718281828) is%(within(0.01)) 1
end
````

☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠

```
num-exp :: (n :: Number) -> Number
````

Returns e raised to the `n`, as a roughnum.  However, if `n` is exact 0, the result is
exact 1.

```
check:
  num-exp(-1) is%(within(0.0001)) (1 / num-exp(1))
  num-exp(0) is 1
  num-exp(1) is%(within(0.0001)) 2.718281828
  num-exp(3) is%(within(0.0001)) num-expt(2.718281828, 3)
  num-exp(710) raises “overflow”
end
````

☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠

```
num-expt :: (n1 :: Number, n2 :: Number) -> Number
````

Returns the `n1` raised to the `n2`th power. The result is exact
if both arguments are exact, except for an exception when `n1` is
zero and `n2` is negative. Furthermore, if `n1` is exact 0 or 1,
or `n2` is exact 0, then the result is exact even if the other
argument is rough.

```
check:
  num-expt(3, 0) is 1
  num-expt(1, 3) is 1
  num-expt(0, 0) is 1
  num-expt(0, 3) is 0
  num-expt(0, -3) raises “division by zero”
  num-expt(2, 3) is 8
  num-expt(2, -3) is 1/8
end
````

☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠

```
num-is-integer :: (n :: Number) -> Boolean
````

Returns true if argument is an exact integer.

```
check:
  num-is-integer(2) is true
  num-is-integer(1/2) is false
  num-is-integer(1.609) is false
  num-is-integer(~2) is false
end
````

☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠

```
num-is-rational :: (n :: Number) -> Boolean
````

Returns true if argument is an exact rational.

```
check:
  num-is-rational(2) is true
  num-is-rational(1/2) is true
  num-is-rational(1.609) is true
  num-is-rational(~2) is false
end
````

☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠

```
num-is-roughnum :: (n :: Number) -> Boolean
````

Returns true if argument is a roughnum.
```
check:
  num-is-roughnum(2) is false
  num-is-roughnum(1/2) is false
  num-is-roughnum(1.609) is false
  num-is-roughnum(~2) is true
end
````

☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠

```
num-is-positive :: (n :: Number) -> Boolean
````

Returns true if argument is greater than zero.

```
check:
  num-is-positive(~-2) is false
  num-is-positive(-2) is false
  num-is-positive(0) is false
  num-is-positive(-0) is false
  num-is-positive(2) is true
  num-is-positive(~2) is true
end
````
☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠

```
num-is-negative :: (n :: Number) -> Boolean
````

Returns true if argument is less than zero.

```
check:
  num-is-negative(~-2) is true
  num-is-negative(-2) is true
  num-is-negative(0) is false
  num-is-negative(-0) is false
  num-is-negative(2) is false
  num-is-negative(~2) is false
end
````

☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠

```
num-is-non-positive :: (n :: Number) -> Boolean
````

Returns true if argument is less than or equal to zero.
```
check:
  num-is-non-positive(~-2) is true
  num-is-non-positive(-2) is true
  num-is-non-positive(0) is true
  num-is-non-positive(-0) is true
  num-is-non-positive(2) is false
  num-is-non-positive(~2) is false
end
````

☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠

```
num-is-non-negative :: (n :: Number) -> Boolean
````

Returns true if argument is greater than or equal to zero.

```
check:
  num-is-non-negative(~-2) is false
  num-is-non-negative(-2) is false
  num-is-non-negative(0) is true
  num-is-non-negative(-0) is true
  num-is-non-negative(2) is true
  num-is-non-negative(~2) is true
end
````

☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠

```
num-is-fixnum :: (n :: Number) -> Boolean
````

Returns true if the argument is represented directly as a JS
double.

```
check:
  num-is-fixnum(10) is true
  num-is-fixnum(~10) is false
  num-is-fixnum(1000000000000000) is true
  num-is-fixnum(10000000000000000) is false
end
````

N.B. Pyret representes exact rationals that are non-integers as tuples, and hence
even small rationals such as 1.5 are considered non-fixnum,
although they could be represented as JS doubles.

☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠

```
num-within :: (tol :: Number) -> ((n1 :: Number, n2 :: Number) -> Boolean)
````

Returns a predicate that checks if the difference of its two
arguments (`n1` and `n2`) is less than `tol`.

```
check:
   1  is%(num-within(0.1))       1
   1  is%(num-within(0.1))      ~1
  ~3  is%(num-within(0.1))      ~3
  ~2  is-not%(num-within(0.1))  ~3
  ~2  is%(num-within(1.1))      ~3
  ~2  is-not%(num-within(~1))   ~3
   2  is-not%(num-within(1))    ~3
   5  is%(num-within(4))         3

   num-within(-0.1)(1, 1.05) raises “negative tolerance”
end
````

☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠

```
within :: (tol :: Number) -> ((s1 :: Any, s2 :: Any) -> Boolean)
````

Returns a predicate that checks if its arguments are guaranteed
to be structurally
equivalent and any numbers in corresponding positions are such
that their difference is less than `tol`.
Notably,
this predicate will fail if either argument contains mutable
objects.

```
check:
  ~2  is-not%(within(0.1))  ~3
  ~2  is%(within(1.1))      ~3

   within(-0.1)(1, 1.05) raises “negative tolerance”

   l3 = [list: ~1]
   l4 = [list: 1.2]
   l3 is%(within(0.5))  l4
   l3 is-not%(within(0.1)) l4
   l3 is%(within(~0.5))  l4
   l3 is-not%(within(~0.1)) l4
end
````

☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠

```
within-now :: (tol :: Number) -> ((s1 :: Any, s2 :: Any) -> Boolean)
````

Returns a predicate that checks if its arguments are currently
structurally
equivalent and any numbers in corresponding positions are such
that their difference is less than `tol`.
Notably,
if the arguments contain mutable structures, the predicate could
fail if they are mutated.

```
check:
  b1 = box(5)
  b2 = box(5)
  l1 = [list: 2, b1]
  l2 = [list: 2.1, b2]

  l1 is-not%(within(0.3)) l2
  l1 is%(within-now(0.3)) l2

  b1!{v: 10}

  l1 is-not%(within-now(0.3)) l2
end
````

☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠

```
within-rel :: (tol :: Number) -> ((s1 :: Any, s2 :: Any) -> Boolean)
````

Returns a predicate that checks if its arguments are guaranteed
to be structurally
equivalent and any numbers in corresponding positions are such
that their relative difference is less than `tol`.
Notably,
this predicate will fail if either argument contains mutable
objects.

```
check:
  l7 = [list: 1]
  l8 = [list: ~1.2]
  l7 is%(within-rel(0.5))  l8
  l7 is-not%(within-rel(0.1)) l8
  l7 is%(within-rel(~0.5))  l8
  l7 is-not%(within-rel(~0.1)) l8
end
````

☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠☠

```
within-rel-now :: (tol :: Number) -> ((s1 :: Any, s2 :: Any) -> Boolean)
````

Returns a predicate that checks if its arguments are currently
structurally
equivalent and any numbers in corresponding positions are such
that their relative difference is less than `tol`.
Notably,
if the arguments contain mutable structures, the predicate could
fail if they are mutated.

```
check:
  b1 = box(5)
  b2 = box(5)
  l1 = [list: 2, b1]
  l2 = [list: 2.1, b2]

  l1 is%(within-rel-now(0.5)) l2
  l1 is-not%(within-rel(0.5)) l2

  b1!{v: 10}

  l1 is-not%(within-rel-now(0.5)) l2
end
````
