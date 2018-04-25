As introduced in the challenges of automata learning in practice, not all concrete input symbols can be executed by the SUL at any given moment. For example, a concrete input symbol representing a button press could not be executed if that button is not visible onscreen. We can often invoke the behavior of the button press, but if this wouldn't be possible in a real-world scenario 

To deal with this challenge, it's possible to constrain when input symbols can be asked to the SUL with the help of predicates. If a predicate is true, the input symbol can be passed to the SUL. If a predicate is false, the input symbol cannot be passed to the SUL. In this case, an error is returned. 

We have 2 kinds of predicates, "regular" predicates and NFA-based predicates. Both can be used with all types of Symbols

## Regular predicates
```java
@Predicate(ID = "PredicateA")
public boolean predA(){
    //some code
};

@Predicate(ID = "PredicateB")
public boolean predB(){
    //some code
};

@FunctionSymbol(symbolID = "FooFunction", predicates = {"PredicateA"})
public void foo() {
    // some code
}

@FieldMethodSymbol(fieldID = "BarField", outputIDs = {"output"}, 
    fieldMethods = {"BarMethod()"}, predicates = {"PredicateB"})
public Bar bar;


@WidgetSymbol(widgetID = "BazButton", outputIDs = {"output"}, 
    events = {"press", "release"},
    predicates = {"PredicateA","PredicateB"})
public Button baz;
```

The above predicates enforce that the behavior tied to the input symbols (i.e. the annotated methods) can only be executed when the given predicates are true. This means that the behavior tied to "FooFunction" can only be executed by the SUL when the function tied to predicate "PredicateA" returns true, that the behavior tied to "Barfield.BarMethod" can only be executed by the SUL when the function tied to predicate "PredicateB" returns true and that the behavior tied to event handling of the press and release events by the BazButton can only be invoked on the SUL when PredicateA and predicateB are both true.

## NFA predicates
```java
@Predicate(ID = "PredicateA")
    public boolean predA(){
        //some code
    };

    @Predicate(ID = "PredicateB")
    public boolean predB(){
        //some code
    };

    @FunctionSymbol(symbolID = "FooFunction", predicates = {"PredicateA"})
    public void foo() {
        // some code
    }

    @FieldMethodSymbol(fieldID = "BarField", outputIDs = {"output"}, 
            fieldMethods = {"BarMethod()"}, predicates = {"PredicateB"})
    public Bar bar;


    @WidgetSymbol(widgetID = "BazButton", outputIDs = {"output"}, 
            events = {"press", "release"},
            predicates = {"PredicateA","PredicateB"})
    public Button baz;
```
