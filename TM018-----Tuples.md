# TM018 --- Tuples

## Summary

Sometimes it's sad that Pyret doesn't have tuples.  This is the start of a
tuple proposal for Pyret.

What if square brackets were for tuples:

    t = [ "fst", "snd", 3 ]

The type syntax for tuples would use the same delimeters:

    [ Number, String, (Boolean -> Boolean) ]

## Uses

###  Use as key-value pairs

This would allow us to change the string-dict constructor to:

    sd = [string-dict: ["a", 5], ["b", 6]]


If we want special-er key-value syntax in constructors, it could desugar to
tuples, which is still easy to type-check.  So

    [string-dict: "a" => 5, "b" => 6]

Could desugar to:

    [string-dict: ["a", 5], ["b", 6]]



###  Getting at tuple contents:

Destructuring tuples requires some thought.

One option is to add destructuring assignment just for tuples:

    [ a, b, c ] = [ 1, 2, 3 ]

The nice thing about this is that it doesn't require any special integration
with cases to start, but it can be added later.  So if you have a list of
pairs, you'd write:

```
fun unzip(l :: List<[a, b]>) -> [ List<a>, List<b> ]:
  cases(List<[a, b]>) l:
    | empty => [ empty, empty ]
    | link(f, r) =>
      [ v1, v2 ] = f
      [ rest1, rest2 ] = unzip(r)
      [ link(v1, rest1), link(v2, rest2) ]
  end
where:
  unzip([list: [1, 2], [3, 4]]) is { [list: 1, 3], [list: 2, 4] }
end
```

Down the road, if pattern matching in cases gets more complete, the matches can
just merge up into the cases patterns.  To start, I think extending let-binding
to handle this case will add enough for us to get a feel for the feature.

This kind of assignment does not nest (e.g. no multiple tuple levels).

We will have to write, e.g. unzip3, unzip4, for larger tuple cases.  I think
for the type system's sake, it's not really worth getting into tuple-size
parametricity.


For arbitrary element access, we could also add special syntax that requires a
number:

    tup.0

gets the thing in first tuple position.  It's a little ugly, but not terrible.
Chaining could get odd:

    tup.0.1.2.3

would be a valid expression.


I think we do want (whether we expose concrete syntax for it or not), an
expression that does this, so we can express tuple deconstruction as a
desugaring rather than as its own operation.  That is,

    [a, b, c] = [x, y, z]

    means...

    t = [x, y, z]
    a = t.0
    b = t.1
    c = t.2


### Type-checking Tuples

One point of this proposal is to add enough syntax to make type-checking tuples
as easy as possible:

    [ e1, e2, ... ] :: [ t1, t2, ... ]


### Representing Tuples

raw-arrays already steal JavaScript array as a datatype (and they probably
deserve to keep it).  I think we'd want a few representations for the simple
cases:

```
function Tuple1(v) {
  this.v = v;
}

function Tuple2(v1, v2) {
  this.v1 = this.v1;
  this.v2 = this.v2;
}

... up to say, Tuple3 ...

And then

function TupleN(vs) {
  this.vs = vs;
}
```

For all further cases.

The compiler ought to be able to generate fast destructuring code for the small
cases (which will look like JS class field lookup to please the JIT), and will
have an extra level of indirection (through an array) for the larger cases.


###  Some things that won't work (at least not right away)

    [tuple: v1, v2, v3]

    tuple-map :: forall a . [ a, ...], (a -> b) -> [ b, ... ]

Because I think we don't want to take on type-checking those "..."s.  Stevie
can teach us how if it becomes important, but it's not _necessary_ complexity
for the use cases we have in mind so far.


