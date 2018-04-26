These are the annotations which can be used to help build the learning setups. Below all annotations are showcased together with a small example.

### @Parameter
The annotation type {@code hermielab.annotations.util.Parameter} is used to create a new parameter which can be referenced in a symbol.

```java
@Parameter(ID = "A")
public String a;
};
    
@FunctionSymbol(symbolID = "B", parameters = {"A"})
public void b(String input) {
    // some code
}
```

### @ParameterGenerator
The annotation type {@code hermielab.annotations.util.ParameterGenerator} is used to create a new parameter which can be referenced in a symbol.
```java

@ParameterGenerator(ID = "A")
public String a(){
    //some code
};
    
@FunctionSymbol(symbolID = "B", parameters = {"A"})
public void b(String input) {
    // some code
}
```

### @Predicate
The annotation type {@code hermielab.annotations.util.Predicate} is used to create a new predicate which can be referenced in a symbol.
```java
@ParameterGenerator(ID = "A")
public boolean a(){
    //some code
};
    
@FunctionSymbol(symbolID = "B", predicates = {"A"})
public void b() {
    // some code
}
```