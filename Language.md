# Reader

Railgun files generally use .rg extension.

## Atoms
```rg
42 # int
3.14 # float
bob # a name
"This is a string" # a string
```

# S-expressions and Sweet-expressions

S-expressions are how you call functions in Railgun. Also called Seqs, They contains a list of expressions between the parenthesis. The first item in the Seq is the function to be called: the items after the first are the arguments passed to the function.

To preserve Seq as it is - that is, to prevent a function call, you can use the "quote", a single `'`, to get the Seq as it is.

```rg
⚡ (double (triple 3))
18
⚡ '(double (triple 3)) 
(double (triple 3))
```

Railgun reader is special, compared to readers in other Lisps: Railgun supports Sweet-expressions, which allow S-expressions to be written without outer parentheses by inferring them from indentations, similar to a language like Python. This follows a few rules:

1. Each newline with same indentation, it is considered a separate list.
2. If the newline below has more indentation, it is considered a child of the parent list, until the dedent.
For example:
```rg
let-fn foo ()
  print "something"
  * 2 3
```
is equivalent of
```rg
(let-fn foo ()
  (print "something")
  (* 2 3))
```
in other Lisps.

In addition, there are also List literals, which are backed by array-like lists:
```rg
[1 2 3]
[3.5 "Lists can be heterogenous", true]
```