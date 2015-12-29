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
A block consists of zero or more statements preceeded by a left curly bracket and succeeded by a right curly bracket.
```
block = '{' statement* '}'
```
An assignment consists of a qualified name, an equal sign and a value
```
qualifiedName '=' value
```