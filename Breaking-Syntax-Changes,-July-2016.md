Syntax Changes
==============

The changes to Pyret released in July 2016 have some syntactic differences and additions, some backwards-incompatible.  This post just details the _syntax_ changes without diving into any new features.

Several of the changes revolve around the addition of tuples, which claim the `;` character for an important purpose, and join objects in using curly braces `{}`.

## ; is no longer an alias for `end`

While tuple syntax:

```
{ expr; ... expr; }
```

isn't formally ambiguous with the presence of semicolons as aliases for ends, or with object literals, it's quite close, and has some jarring interactions.  For example, a tuple of anonymous functions that end in semicolons:

```
{ lam(x): x + 1;; lam(y): y + 2;; }
```

This gets into some odd-looking situations quickly, and depending on future uses of optional ending semicolons in tuples and other block-shaped expressions in tuples, this is an unnecessary clash.  So the first breaking syntactic change is:

The fix in this case is simple: just change any existing semicolons in the program to be `end` instead, and then rejoice in your ability to program with tuples.



## Curly-Brace Function Literals

One reason for having `;` was to make writing anonymous functions like `lam(x, y): (x * x) + (y * y) end` less laborious.  Pyret has long lacked a good, concise anonymous function syntax anyway (`;` was always a stopgap), so this prompted the addition of a new shorter syntax for anonymous functions (though `lam` still works just as it did before):

```
{(x, y): (x * x) + (y * y)}
```

This new form saves 5 characters (instead of `lam end`, with a typically-required space before the `end`, there are two braces).  It also avoids a common case where `end` would be "floating" in the middle of a line.

The new form still has all the same ability to specify annotations, with precisely the same syntax as `fun` and `lam` use, so you can also write:

```
{(x :: Number, y :: Number) -> Number: (x * x) + (y * y)}
```

to fully specify the function's argument and return types.

## Explicit `method` fields

Since the beginning, you could write an object with method fields in Pyret as by writing the name of the method before an open parenthesis, as in `dist-from-0` below:

```
{
  x: 10,
  y: 20,
  dist-from-0(self):
    num-sqrt((self.x * self.x) + (self.y * self.y))
  end
}
```

With the addition of tuples, these method clauses become much closer to ambiguous, for example in this expression, which might be a singleton tuple and might be an object at first glance:

```
{
  dist-from-0(self, x, y):
    num-sqrt((x * x) + (y * y))
  end
}
```

When we get to expressions like this, while it's reasonable to write a general parser that can sort out the ambiguities (especially since we distinguish `,` for objects and `;` for tuples), it becomes surprisingly difficult to write _editor modes_ that can do reasonable indenting and begin/end matching.  This is because editor modes generally have much less than full parsing support available.

Because of both the difficulty of working with editor tools, and the potential for visual similarity problems, a `method` keyword is now required in front of method fields:

```
{
  x: 10,
  y: 20,
  method dist-from-0(self):
    num-sqrt((self.x * self.x) + (self.y * self.y))
  end
}
```

This makes it much more obvious when the body of a curly-braced sequence is an object versus when it is a tuple.

