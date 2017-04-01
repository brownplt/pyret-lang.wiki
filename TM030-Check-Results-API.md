# Check Results API

**See the [#checker-api](https://github.com/brownplt/pyret-lang/tree/checker-api) branch for progress.**

Goal: define and implement a (JavaScript) interface that can be used from both `pyret-lang` and `code.pyret.org` that easily transforms the monolithic, black-boxed "run result" into a relatively-flat plain object/record which gives a detailed account of either errors or all check results.

## Potential Use Cases

- Automated grading, e.g. for Brown's CS019 and CS173, tends to be an iterated exercise in complexity which requires some TA have understanding of Pyret internals. An API like this, supported from `pyret-lang`, would make that much easier. NOTE: We aren't discussing being able to override the `my-gdrive` and/or `shared-gdrive` imports in this document, but that would also be nice.

- code.pyret.org could use this to save the headache of maintaining _separate_ code that must do runtime/stack management in order to dive into Pyret objects to extract relevant data

## Example: Successfully Ran

We would like to be able to run the following program:

```pyret
print("Invocation of print\n")

check "first block":
  empty.first raises "not-found"
  empty.first raises "foo"
  [list: 1,2,3,4,5].first is 1
  [list: 2,4,6,8].first is 1
end

print-error("Invocation of print-error\n")

check "second block":
  [list: 1].first raises "not-found"
end

print("Another invocation of print\n")

fun add-one(x :: Number) -> Number:
  x + 1
where:
  add-one(0) is 1
  add-one(1) is 1
end

check "third block":
  add-one(1) is 2
end

print-error("Another invocation of print-error\n")
```

and get data that looks something like this:

```javascript
{
    "timestamp": 1491068390993,
    "is-error": false,
    "message": "",
    "error": null,
    "report": {
        "result": {
            "blocks": [
                {
                    "is-error": false,
                    "reason": "",
                    "tests": [
                        {
                            "passed": true,
                            "reason": "",
                            "fancy-reason": "",
                            "loc": "line 4, column 2"
                        },
                        {
                            "passed": false,
                            "reason": "Got unexpected exception  Evaluating the field lookup expression at file:///home/alex/pyret-examples/example.arr:5:2-5:13 errored. The left side was an object that did not have a field named `first`: [list: ] when expecting  \"foo\"",
                            "fancy-reason": "Got unexpected exception  Evaluating the field lookup expression at file:///home/alex/pyret-examples/example.arr:5:2-5:13 errored. The left side was an object that did not have a field named `first`: [list: ] when expecting  \"foo\"",
                            "loc": "line 5, column 2"
                        },
                        {
                            "passed": true,
                            "reason": "",
                            "fancy-reason": "",
                            "loc": "line 6, column 2"
                        },
                        {
                            "passed": false,
                            "reason": "Values not equal 2 1",
                            "fancy-reason": "Values not equal 2 1",
                            "loc": "line 7, column 2"
                        }
                    ],
                    "failed": 2,
                    "total": 4,
                    "passed": 2
                },
                {
                    "is-error": false,
                    "reason": "",
                    "tests": [
                        {
                            "passed": false,
                            "reason": "No exception raised, expected \"not-found\"",
                            "fancy-reason": "No exception raised, expected \"not-found\"",
                            "loc": "line 13, column 2"
                        }
                    ],
                    "failed": 1,
                    "total": 1,
                    "passed": 0
                },
                {
                    "is-error": false,
                    "reason": "",
                    "tests": [
                        {
                            "passed": true,
                            "reason": "",
                            "fancy-reason": "",
                            "loc": "line 21, column 2"
                        },
                        {
                            "passed": false,
                            "reason": "Values not equal 2 1",
                            "fancy-reason": "Values not equal 2 1",
                            "loc": "line 22, column 2"
                        }
                    ],
                    "failed": 1,
                    "total": 2,
                    "passed": 1
                },
                {
                    "is-error": false,
                    "reason": "",
                    "tests": [
                        {
                            "passed": true,
                            "reason": "",
                            "fancy-reason": "",
                            "loc": "line 26, column 2"
                        }
                    ],
                    "passed": 1,
                    "total": 1,
                    "failed": 0
                }
            ],
            "message": "Passed: 4; Failed: 4; Ended in Error: 0; Total: 8\n",
            "errored": 0,
            "passed": 4,
            "failed": 4,
            "total": 8
        },
        "stats": {
            "bounces": 16,
            "tos": 16,
            "time": [
                0,
                15138850
            ]
        },
        "stdout": "Invocation of print\nAnother invocation of print\n",
        "stderr": "Invocation of print-error\nAnother invocation of print-error\n"
    }
}
```