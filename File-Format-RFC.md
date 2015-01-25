<br />
<br />
#<div align=center>Egoboo File Format Revision</div>
<br />
<br />
<div align=center>Egoboo Developer's Request for Comments ● Michael Heilmann (Developer) ● January 2015</div>
<br />
<br />
<br />
  
  
    
    
  
**Status of this Memo**

  This document explores possibilities of improving Egoboo's declarative
  file formats and requests discussion and suggestions for the improvements.

- _Maintainer_:   Michael Heilmann
- _Last updated_: 2015-01-25


**TABLE OF CONTENTS**

  I. Introduction

 II. Nominal Bindings

III. Values and Expressions

 IV. Schemas
 
## 1 Introduction

   Egoboo uses sequences of assignments of values to variables to describe
   properties of game objects. This declarative approach has turned out to be
   sufficiently easy and sufficiently powerful to describe many relevant aspects
   of the game. However, one problem of those sequences of assignments is, that
   the variable being assigned is never explicitly mentioned rather the position
   of the assignment in the its enclosing list of assignments determines the
   variable being assigned. This positional binding scheme turned out be
   problematic for multiple reasons:

 * If such a sequence is edited (by a human or a by a program), the editor
   needs to track the position of the value he is editing in order to know
   which *variable* this value is assigned to. This is difficult and error
   prone.
 * The intention of an editor is to assign named variables values. In fact,
    referencing them by position or even an index is an indirection of this
    intention. This is counter-intuitive.
 * _TODO_
    
For those reasons, this document proposes a new nominal assignment schema to
replace the existing reference-by-position schema. Which can be found in
part *1 "Nominal Bindings"* of this document.
	
	
The atomic building blocks of assignments under the reference-by-name schema
are names and values. This document explores ways to make most out of those
those two concepts to increase the expressiveness of Egoboo's declarative
approach: In particular the anatomy of values is investigated in part *2:
"Values and Expressions"*. 

*TODO: Schemas and Verification*

## Notation
This document uses [attribute grammars](https://en.wikipedia.org/wiki/Attribute_grammar).
Lists are used in the following attribute computations. 

The tables below outline the simple (functional) language used in attribute computations

| Expression     |                                          |
|----------------|------------------------------------------|
|`[]`            | empty list                               |
|`[e]`           | list with single element `e`             |
|`L0 ++ L1`      | concatenation of list `L0` and list `L1` |
|`(e ? e0 : e1)` | if `e` evaluates to true, the expression evaluates to `e0`, otherwise to `e1`     |

| Statement             |                                                             |
|-----------------------|-------------------------------------------------------------|
| `A.x = B.y`           | assignment of `B.x` to `A.x`                                |
| `if e then s0 else s1`| if `e` evaluates to true, `s0` is evaluated, otherwise `s1` |


## Nominal Bindings
The property that the position of an assignment in the sequence determines the variable being assigned is called positional binding. This document proposes to exchange positional binding to a name binding such that names are used to denote which variable(s) are assigned in an assignment statement.

> **Example** 
  When using positional assignments the reader streams the following sequence
  of tuples
  ```
  "John Doe", "24", "Jane Doe", "47"
  ```
  The reader may map the first element of that sequence to the name attribute
  of the character, the second element to its age and the 3rd and 4th element
  to the name and the age of the character's mother.
  
> However, if the sequence was changed to
   ```
  "Jane Doe","24","John Doe","47"
  ```
  \- for instance when the lines are swapped by accident - then *John Doe* would be
  the mother of *Jane Doe* and the mother would be younger than her child.

Proposal:
We propose to exchange positional binding to a name binding such that names are used to denote which variable(s) are assigned in an assignment statement. 

The following attributed grammar describes Egoboo's current positional approach:

```
list  := stats        { list.InS = []; list.OutS = stats.OutS
                        stats.InI = 0 }
stats := stat statsT  { stat.InI = stats.InI; statsT.InI = stat.OutI; stats.OutI = statsT.OutI
                        stat.InS = stats.InS; statsT.InS = stat.OutS; stats.OutS = statsT.OutS }
       | .
statsTail := stats    { stats.InS = statsTail.InS; statsTail.OutS = stats.OutS }
           | .
stat := assignStat    { assignStat.InS = stat.InS; stat.OutS = assignStat.OutS
                        assignStat.InI = stat.InI; stat.OutI = assignStat.OutI }
assignStat := value   { assignStat.OutS = assignStat.InS ++ [(var[assignStat.InI] <- value)]
                        assignStat.OutI = assignStat.InI }
```
The grammar describing the positional approach is more simplistic:
```
list  := stats                 { list.InS = []; list.OutS = stats.OutS }
stats := stat statsT           { stat.InS = stats.InS; statsT.InS = stat.OutS; stats.OutS = statsT.OutS }
       | .
statsTail := stats             { stats.InS = statsTail.InS; statsTail.OutS = stats.OutS }
           | .
stat := assignStat             { assignStat.InS = stat.InS; stat.OutS = assignStat.OutS }
assignStat := name '=' value   { assignStat.OutS = assignStat.InS ++ [(var(name) <- value)] }
```

## Values and Names

## Schemas and Verification