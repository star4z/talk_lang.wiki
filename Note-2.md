Some further terminology and methods of meaning have been established.

The Noun class
==============

Nouns store information about nouns. Nouns mainly store a 'value', usually a string, though it may store other value types. 

Nouns also store fields, which are also Nouns. Fields are stores in a dict, where all keys are strings and all values are Nouns. The Noun class accepts dictionary assignment using `__getitem__` and `__setitem__` for access to fields. These methods also auto-cast parameters to and from Nouns when appropriate.

Nouns have a system of supertypes, albeit one much simplified from a standard Python/OOP model. Nouns have a tuple of strings indicating the names of all their supertypes. All nouns have 'Noun' as a supertype. The proper way to check the type of an object is to call Noun.is_a('type').

Nouns also have an has_a('type') method, which checks for a field of the given type. `Does Ben have a job?` is equivalent to `root['Ben'].has_a('job')`.

Fields, values, and supertypes are namespaced under _value, _fields, and _supertypes and accessible via value() and supertypes().

On storing negations of values
==============================

It appears it is not obvious how to store negative information.

For example: `Ben does have a job. Does Ben have a job?` obviously should produce the answer `yes`, and similarly, `Ben does not have a job. Does Ben have a job?` should produce the answer `no`. The problem here is how to store this information. 

Some ideas:
- Ben.job = True/False
- Ben.job = Noun('job')/None
- Ben.job = Noun('job')/raises Error()

I think the last option seems the most helpful. Since the creation of the 

Miscellaneous
=============
The Talk object is a Noun; all Nouns in a session are children of a Talk object.

I think it is also reasonable to support basic mathematical syntax, such as `x + 1`, and so on. 

On comments
===========
Support for comments does not yet exist. I'm not sure what form comments would take. Currently, new lines and other spaces between sentences are ignored, such that `Ryan is fast.\nJane is fast.` and `Ryan is fast. Jane is fast.` are identical. `This is a statement. (This is a comment.) This is another statement.` Could work as a potential format, but it could produce unfortunate overlap with a mathematical use of parentheses, which I would argue take priority since if Talk is to function as a language, I think convenient math usage take priority over convenient looking comments.

On the goals of the language
============================

While Talk is obviously an inconvenient language compared to modern languages since it's primary intention (to look like the English language) is a cosmetic one, Talk is not intended to be inconvenient.

Text from the new readme
========================

Talk parses text to determine sentence structure and creates code structures internally to maintain the logic between
them.

In basic usage, Talk will consist of stating data and asking questions in order to produce an output.

Here's an example (that may not work yet) for calculating the nth Fibonacci number:

```
A dummy uses numbers.
A dummy can calculate.
A dummy requires a number to calculate.
When the dummy calculates, if the number equals 1, then the result is 0.
When the dummy calculates, if the number equals 2, then the result is 1.
When the dummy calculates, if the number is greater than 2, then the result is the sum of calculating (the number minus
1, and calculating (the number minus 2).
The dummy calculates with 8.
What is the result?
```

The expected result is `13`.

Note that the parentheses are needed to specify the difference between foo(a) - b and foo(a - b).

Numbers is a library of Nouns and Verbs to handle basic math with integers and floats. `The dummy uses numbers.` is 
intended as an import statement of this library.