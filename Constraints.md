As introduced in the challenges of automata learning in practice, not all concrete input symbols can be executed by the SUL at any given moment. For example, a concrete input symbol representing a button press could not be executed if that button is not visible onscreen. We can often invoke the behavior of the button press, but if this wouldn't be possible in a real-world scenario 

To deal with this challenge, it's possible to constrain when input symbols can be asked to the SUL with the help of predicates. If a predicate is true, the input symbol can be passed to the SUL. If a predicate is false, the input symbol cannot be passed to the SUL. In this case, an error is returned. 

We have 2 kinds of predicates, "regular" predicates and NFA-based predicates. Both can be used with all types of Symbols:
```java

```


