## Motivation

Our current method to ANF raw array is very inefficient: we have an ANF variable for each element in the array. Then, at the final step, we put every ANF'ed elements together in an array. This results in unnecessary storing/loading these values to/from Pyret's stack frame and a very bloated generated code. The optimization solves these problems.

An example of the current generated code (pseudocode):

```
if (isActivationRecord) {
    anf_array_val$1 = ...
    anf_array_val$2 = ...
    ...
    anf_array_val$999 = ...
    ...
}

try {

switch($step) {
case 0:
    anf_array_val$1 = ...
case 1:
    anf_array_val$2 = ...
case ...:
    ...
case 999:
    anf_array_val$999 = ...
case 1000:
    anf_array = [anf_array_val$1, anf_array_val$2, ..., anf_array_val$999]
...
}

} catch {
    frame = makeActivationRecord([anf_array_val$1, anf_array_val$2, ..., anf_array_val$999, ...])
    ...
}
```

## Proposal

The proposed optimization is to create an array to hold ANF'ed elements in the first step. Then, we can continuously put each ANF'ed element to the array. 

An example of the proposed generated code (pseudocode):

```
if (isActivationRecord) {
    anf_array = ...
    ...
}

try {

switch($step) {
case 0:
    anf_array = new Array(1000)
case 1:
    anf_array[0] = ...
case 2:
    anf_array[1] = ...
case ...
    ...
case 1000:
    anf_array[999] = ...
...
}

} catch {
    frame = makeActivationRecord([anf_array, ...])
    ...
}
```

Concretely, we introduce a new ANF expression called `a-arr-let` which acts like `a-let` but uses an array cell instead of a normal variable. And when ANF'ing a raw array, we use this new `a-arr-let` instead.

## Result

Currently, the following code:

```
fun f(x): x end
[list: f(1), f(2), ..., f(3000)]
```

take 5 minutes to compile. Worse, it eventually crashes. The proposal should solve the problem and drastically boost the compiling time.