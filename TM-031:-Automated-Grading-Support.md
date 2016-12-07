# Automated Grading Support

Goal: define and implement a (JavaScript) interface that can run a set of test suites of an assignment against a set of implementations, exporting data as needed.

## Motivation

The pedagogy that Brown's CS019 and CS173 have adopted involves having students hand in two files: `foo-code.arr` and `foo-tests.arr`. The former would be an implementation of some specified functions, and may contain implementation-dependent tests, while the latter would contain implementation-_independent_ tests. Evaluation of the submission involves both checking `foo-code.arr` for correctness, by running the staff's test suite against it, as well as checking `foo-tests.arr` for its ability to classify incorrect implementations, by running it against one known-correct implementation ("gold") and some number of known-buggy implementation ("coals").

As a result, for each assignment, there's a lot of (a) iterations of Pyret-running-something that need to happen, and (b) data to be collected.

## Spec

- Input: directory of submissions, test suite, gold, coals
- Output: data!

## Requirements
- [Checker Result API](https://github.com/brownplt/pyret-lang/wiki/TM030:---Check-Results-API)
- Ability to have `import my-gdrive("foo-code.arr")` resolve to a specific, chosen replacement for `foo-code.arr`.
- Ability to have `shared-gdrive` imports resolve correctly from the command-line.


## Desirable
- Awareness of and/or integration with Captain Teach.
- Web interface. There's some work on the `grade` branch of `code.pyret.org`, which was able to get the job done this semester. It wasn't great, but it worked.