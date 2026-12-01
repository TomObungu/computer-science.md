# Recursive Data structures
You know that certain recursive data structures (like trees and graphs) can be efficient data representations for lots of problems. This can be organisational hierarchies, file storage and processing relationships.

It is possible to implement storage of these structures in relational data bases, however they can be difficult to query effectively.

Consider a management example let's say if we want a list of `Y` for a given person `X` where either `X`directly reports to `Y` or `Y` manages whoever `X` directly reports to

```datalog
manages(Y,X) :- directreport(Y, X)
manages(Y,X) :- directreport(Z, X), manages(Y, Z)
```

# Datalog
- atoms start with a lowercase letter or are gaurded by quotes
- variables start with an upper case letter or an underscore
- numbers can be integers or floats
- compound terms are an atoms followed by terms as arguments:
```datalog
compoundterm(thisIsATerm, someOtherTerm).
```
# Datalog rules
Datalog programs are simple lists of compound terms in Horne clauses. 

Compound terms involving only atoms are facts, known to be true:
```datalog
human(socrates). % short form
human(socrates) :- true.
```

You can use variables to describe rules grounded in your facts.:
```datalog
human(X) :- twoFoot(X), noFeathers(X).
mortal(X) :- human(X).
```

Once your database of facts and rules is loaded, you can query it in the interpreter:
```datalog
>>> ?- human(socrates)
>>> true.
>>> 
>>> ?- mortal(Y)
>>> Y = socrates 
```


