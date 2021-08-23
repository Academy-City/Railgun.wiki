# Reader

Railgun files generally use .rg extension.

## Atoms
```rg
42 # int
3.14 # float
bob # a name
"This is a string" # a string
```

Railgun reader is special, compared to readers in other Lisps: Railgun supports Sweet-Expressions, which allow S-expressions to be written without outer parentheses by inferring them from indentations, similar to a language like Python. This follows a few rules:

- Each newline with same indentation, it is considered a separate list.
- If the newline below has more indentation, it is considered a child of the parent list, until the dedent.