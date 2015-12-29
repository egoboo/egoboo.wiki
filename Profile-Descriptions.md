# Profile Descriptions

## Syntax

A unit consists of zero or more statements
```
unit = statement*
```
A statement is either a block or an assignment
```
statement = block | assignment
```
A block consists of zero or more statements preceeded by a qualified name and a left curly bracket and succeeded by a right curly bracket.
```
block = qualifiedName '{' statement* '}'
```
An assignment consists of a qualified name, an equal sign and a value
```
assignment = qualifiedName '=' value
```

## Semantics
### Evaluation of statements
A statement is evaluated in a namespace determined by the blocks enclosing the statement. The namespace is computed by concatenating the qualified names of the blocks from the outer- to the innermost block. A statement
not enclosed by any block is evaluated in the *empty namespace*. 

### Evaluation of assignments
An assignment assigns a variable a value. To determine the name of the variable, the qualified name of the assignment is appended to the namespace in which the statement is evaluated.
