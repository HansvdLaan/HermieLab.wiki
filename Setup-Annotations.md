These are the annotations which can be used to set details about the learning setup, such as which methods should be called to start, initialize and shut down the SUL and which methods should be called to ensure equivalence between queries. Below all annotations are showcased together with a small example. More information about their exact workings can be found in the JavaDoc.

### @Start

```java
@Start(automaton = "MealyMachine")
@Override
public static void main(String[] args) throws Exception { 
    // code
}

### @Shutdown

### @Initialize

### @PreQuery

### @PostQuery

### @PreInputInvocation

### @PostInputInvocation

### @PreOutputInvocation

### @PostOutputInvocation



