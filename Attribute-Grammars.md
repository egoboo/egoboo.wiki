<br />
<br />
#<div align=center>Attribute Grammars</div>
<br />
<br />
<div align=center>Informative ● Michael Heilmann (Developer) ● January 2015</div>
<br />
<br />
<br />

# Introduction
This document describes the [attribute grammars](https://en.wikipedia.org/wiki/Attribute_grammar) used in some parts of the Wiki. 

The tables below outline the simple (functional) language used in attribute computations

| Expression     |            |
|----------------|------------|
|`[]`            | empty list |
|`[e]`           | list with single element `e` |
|`L0 ++ L1`      | concatenation of list `L0` and list `L1` |
|`(e ? e0 : e1)` | if `e` evaluates to true, the expression evaluates to `e0`, otherwise to `e1` |

| Statement             |                                                             |
|-----------------------|-------------------------------------------------------------|
| `A.x = B.y`           | assignment of `B.x` to `A.x`                                |
| `if e then s0 else s1`| if `e` evaluates to true, `s0` is evaluated, otherwise `s1` |

Syntax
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