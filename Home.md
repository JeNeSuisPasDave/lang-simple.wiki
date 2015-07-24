# lang-simple Project Overview

This project is a completely pedestrian excercise in parsing and semantics.

The *simple* language that is used as the target for the exercise is inspired by the SIMPLE language introduced and informally described in the second chapter of [Tom Stuart's book *Understanding Computation*](http://shop.oreilly.com/product/0636920025481.do).

Simple has variables, numbers, and booleans. It has assignment statements, if-else statements, and while statements. It has arithmetic expressions, logical and, logical or and logical not. It has greater than and less than conditionals.

At the moment, the language looks something like C, but lacks functions, type definitions, comments, and many statements and operators that one would expect in a fully formed language.

You can read more details about the [language specifications](./LangSpec) as currently implemented.

## Example

As simple program to calculate &phi;, the [golden ratio][phi].

```
phi = 0;
x0 = 0;
x1 = 4567;
x2 = 7654;
i = 0;
limit = 24;
while (i < limit)
{
  i = i + 1;
  x0 = x1;
  x1 = x2;
  x2 = x1 + x0;
  phi = x2 / x1;
}
```

To compile and execute the program using lang-simple, I can use a Python script like this:

```python
from pypeg2 import parse
import parsing.parsing_simple as p

import sys
import io

# Load the source file
#
fn = sys.argv[1]
src = None
with open(fn, "r", encoding="utf-8") as f:
    src = f.read()

# Parse and compile the program
#
ast = parse(src, p.Program)
smpl = ast.to_simple()

# Execute the program
#
env = dict([])
env2 = smpl.evaluate(env)

# Print the result
#
print("phi is approximately {0}".format(env2['phi']))
```

and put the program source code in a file `example.simple` and run it with the following bash script:

```bash
#! /bin/bash
#
export PYTHONPATH=`pwd`/src
python -i do.py example.simple
```

If I do that, I get this result:

```
phi is approximately 1.6180339887551451
```

The source code for something very close to the above example can be found in `examples/phi` of the [GitHub repo][src].

Alternatively, I could have just had the program be the while statement, and provide initialized variables in the environment passed in to the `evaluate()`.

```python
from simple.simple_expressions import Number

env = dict([
    ('phi', Number(0)),
    ('x0', Number(0)),
    ('x1', Number(4567)),
    ('x2', Number(7654)),
    ('i', Number(0)),
    ('limit', Number(24))])
```

[phi]: https://en.wikipedia.org/wiki/Golden_ratio
[src]: https://github.com/jenesuispasdave/lang-simple
