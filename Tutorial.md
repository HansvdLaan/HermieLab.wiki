Welcome! This tutorial was designed those who are completely new to the field of automata learning and Model-Based Testing and prefer a quick guided tour through the workings of HermieLab and see what it has to offer. 

In this tutorial, we will create a behavioral model of a simple music player. If you haven't got any experience with automata learning, please first read this [short introduction](https://github.com/HansvdLaan/HermieLab/wiki/Automata-Learning-%28Basic%29). At the end of this tutorial, you'll understand the HermieLab and will be able to use it effectively in your projects.

## step 1: Install HermieLab
See [Getting Started](https://github.com/HansvdLaan/HermieLab/wiki/Getting-Started).

## step 2: Download the Music Box Example
//TODO: Add image of Music Box Example

Download the [Music Box Example](https://github.com/HansvdLaan/HermieLab-MusicBoxExample).

During this tutorial, we're going to learn a behavioral model of a simple MVC-style music player. It has 3 Buttons, a Song button which when pressed starts a song, a Rhythm button which when pressed starts a rhythm and a Quit button which stops what is currently playing. A rhythm and a song can be played at the same time.

## step 3: Add maven dependencies
See [Getting Started](https://github.com/HansvdLaan/HermieLab/wiki/Getting-Started).

## step 4: Annotate all the things!
As a model, we want to capture which actions lead to which state of the music box. Given a certain combination of button presses, for example Song, Song, Rhythmn we want to know in which state the Music Box is.

To generate a learner setup which can learn this model, we need to provide it with 5 critical pieces of information. We need to indicate:
1. which kind model we want it to learn (DFA/Mealy Machine),
2. how the Learner can start the program,
3. how the Learner can reset the program,
4. which methods the learner should use as inputs of the model,
5. how we want to measure the effects of the method (output of the method, what state the program or certain variables are in or any other criteria)

We will provide this information to the learning setup and it's different components through annotations. Let's start!

First, we need to indicate what kind of model we want to learn and how the Learner can start the program. We can do this with the Start Annotation. Annotate the `start(Stage)` method in `Main` with `@Start(automaton = "MealyMachine")`. Make sure to put the annotation above the `@Override` annotation. HermieLab annotations always need to be on top of other annotations.

```java
@Start(automaton = "MealyMachine")
@Override
public void start(Stage primaryStage) throws Exception { 
    // code
}
```

Now we will indicate how the Learner can reset this program. In this demo example we have included a `reset()` method for convenience. Annotate the `reset()` method with `@PostQuery()`. This tells the Learner that this method should be executed after every query.

```java
@PostQuery()
public void reset(){
    // code
}
```

Often applications don't have such a handy function and some parts have to be reset manually. For more information how to do this, please take a look at the adapter documentation //TODO Link.

Lastly, we will indicate which methods the learner should use as inputs of the model and how we want to measure the effects of the method. 

Whenever a button is pressed in a JavaFX application, a pressed event is generated and it will be captured by the event handlers of these buttons. Therefore, we will use the methods which are called on button pushes as input. Annotate the event handler methods in `Controller` with the `@FunctionSymbol` annotation.

```java
@FunctionSymbol(symbolID = "rhythmPushed", outputID = "state")
public void rhythmPushed(ActionEvent actionEvent) {
    //code
}

@FunctionSymbol(symbolID = "songPushed", outputID = "state")
public void songPushed(ActionEvent actionEvent) {
    //code
}

@FunctionSymbol(symbolID = "quitPushed", outputID = "state")
public void quitPushed(ActionEvent actionEvent) {
    //code
}
```

Note how we have set the outputID to "state". This is because we don't want to observe the output of this function but instead observe the state of the Music Box. outputID tells the learner which method to call whenever this function has been executed to observe the state of the program. Annotate the `getState()` function in the Controller.

```java
@OutputFunction(ID = "state")
public String getState() {
    //code
}
```

Now the learner knows that it should call this method to observe the state of the program.

Congratulations, we have now provided all information our learning setup needs to successfully learn a model of our program. We can start generating the setup!

## step 5: Generate the setup
To generate the setup, we have to perform 2 steps. First, we have to generate a settings file containing all the information necessary to generate the setup. Secondly we have to generate the components from this settings file. This can be done using annotation Processors. 

First, add the `hermielab.processor.AnnotationsProcessor` to your annotations processors. 
<details>
<summary>Your POM then should look like this:</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>groupId</groupId>
    <artifactId>TTMusicPlayerDemo</artifactId>
    <version>1.0-SNAPSHOT</version>

    <properties>
        <graphwalker.version>3.4.2</graphwalker.version>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>
    </properties>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.6.1</version>
                <configuration>
                    <source>1.8</source>
                    <target>1.8</target>
                    <encoding>UTF-8</encoding>
                    <showWarnings>true</showWarnings>
                    <annotationProcessors>
                        <!--<annotationProcessor>hermielab.processor.AnnotationsProcessor</annotationProcessor>-->
                        <annotationProcessor>hermielab.processor.BasicLearningSetupProcessor</annotationProcessor>
                    </annotationProcessors>
                </configuration>

            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-resources-plugin</artifactId>
                <version>3.0.2</version>
                <configuration>
                    <encoding>UTF-8</encoding>
                </configuration>
            </plugin>
            <plugin>
                <groupId>org.graphwalker</groupId>
                <artifactId>graphwalker-maven-plugin</artifactId>
                <version>${graphwalker.version}</version>
                <!-- Bind goals to the default lifecycle -->
                <executions>
                    <execution>
                        <id>generate-test-sources</id>
                        <phase>generate-test-sources</phase>
                        <goals>
                            <goal>generate-test-sources</goal>
                        </goals>
                    </execution>
                    <execution>
                        <id>test</id>
                        <phase>test</phase>
                        <goals>
                            <goal>test</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>

    <dependencyManagement>
        <dependencies>
            <!--
                Import all dependencies declared by LearnLib. This also
                imports all automatalib dependencies in a matching
                version.
            -->
            <dependency>
                <groupId>de.learnlib</groupId>
                <artifactId>learnlib-parent</artifactId>
                <version>0.12.0</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <dependencies>

        <dependency>
            <groupId>hansvdlaan.hermielab</groupId>
            <artifactId>annotations</artifactId>
            <version>0.1-SNAPSHOT</version>
        </dependency>

        <dependency>
            <groupId>hansvdlaan.hermielab</groupId>
            <artifactId>processor</artifactId>
            <version>0.1-SNAPSHOT</version>
        </dependency>

        <!-- For the annotatation unit testing -->
        <dependency>
            <groupId>com.google.testing.compile</groupId>
            <artifactId>compile-testing</artifactId>
            <version>0.13</version>
            <scope>test</scope>
        </dependency>

        <!-- Basic LearnLib functionalities -->
        <dependency>
            <groupId>de.learnlib</groupId>
            <artifactId>learnlib-core</artifactId>
        </dependency>

        <dependency>
            <groupId>de.learnlib</groupId>
            <artifactId>learnlib-counterexamples</artifactId>
        </dependency>

        <dependency>
            <groupId>de.learnlib</groupId>
            <artifactId>learnlib-basic-eqtests</artifactId>
        </dependency>

        <dependency>
            <groupId>de.learnlib</groupId>
            <artifactId>learnlib-simulator</artifactId>
        </dependency>

        <dependency>
            <groupId>de.learnlib</groupId>
            <artifactId>learnlib-drivers-basic</artifactId>
        </dependency>

        <!-- A cache filter eliminates duplicate queries -->
        <dependency>
            <groupId>de.learnlib</groupId>
            <artifactId>learnlib-cache</artifactId>
        </dependency>

        <!-- Dependencies for commonly used learning algorithms -->
        <dependency>
            <groupId>de.learnlib</groupId>
            <artifactId>learnlib-lstar-generic</artifactId>
        </dependency>

        <dependency>
            <groupId>de.learnlib</groupId>
            <artifactId>learnlib-ttt</artifactId>
        </dependency>

        <dependency>
            <groupId>de.learnlib</groupId>
            <artifactId>learnlib-dhc</artifactId>
        </dependency>

        <dependency>
            <groupId>de.learnlib</groupId>
            <artifactId>learnlib-discrimination-tree</artifactId>
        </dependency>

        <dependency>
            <groupId>de.learnlib</groupId>
            <artifactId>learnlib-kearns-vazirani</artifactId>
        </dependency>

        <!-- Example automata that ship with LearnLib -->
        <dependency>
            <groupId>de.learnlib.testsupport</groupId>
            <artifactId>learnlib-learning-examples</artifactId>
            <scope>compile</scope>
        </dependency>

        <!-- For visualization purposes -->
        <dependency>
            <groupId>net.automatalib</groupId>
            <artifactId>automata-commons-dotutil</artifactId>
        </dependency>

        <dependency>
            <groupId>net.automatalib</groupId>
            <artifactId>automata-jung-visualizer</artifactId>
            <scope>runtime</scope>
        </dependency>

        <dependency>
            <groupId>org.javassist</groupId>
            <artifactId>javassist</artifactId>
            <version>3.20.0-GA</version>
        </dependency>

        <dependency>
            <groupId>org.graphstream</groupId>
            <artifactId>gs-core</artifactId>
            <version>1.3.1-SNAPSHOT</version>
            <scope>system</scope>
            <systemPath>${project.basedir}/lib/gs-core-1.3.1-SNAPSHOT.jar</systemPath>
        </dependency>

        <dependency>
            <groupId>Jflap</groupId>
            <artifactId>Jflap</artifactId>
            <version>1.7.0</version>
            <scope>system</scope>
            <systemPath>${project.basedir}/src/main/resources/jflaplib-cli-1.3-bundle.jar</systemPath>
        </dependency>

        <dependency>
            <groupId>org.graphwalker</groupId>
            <artifactId>graphwalker-core</artifactId>
            <version>${graphwalker.version}</version>
        </dependency>
        <dependency>
            <groupId>org.graphwalker</groupId>
            <artifactId>graphwalker-io</artifactId>
            <version>${graphwalker.version}</version>
        </dependency>
        <dependency>
            <groupId>org.graphwalker</groupId>
            <artifactId>graphwalker-java</artifactId>
            <version>${graphwalker.version}</version>
        </dependency>
        <dependency>
            <groupId>org.graphwalker</groupId>
            <artifactId>graphwalker-maven-plugin</artifactId>
            <version>${graphwalker.version}</version>
        </dependency>


        <!-- https://mvnrepository.com/artifact/junit/junit -->
        <dependency>
            <groupId>junit</groupId>
            <artifactId>junit</artifactId>
            <version>4.12</version>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>junit</groupId>
            <artifactId>junit</artifactId>
            <version>4.12</version>
        </dependency>


    </dependencies>
</project>
```
</details>

Run the following maven command: `mvn clean compile -X`. A settings file will then be generated. This settings file contains all information necessary for the next annotation processor to generate all the components that make up the learning setup. 

Swap out the first annotation processor with the other annotation processor:
`hermielab.processor.BasicLearningSetupProcessor`. Rerun `mvn clean compile -X`. Afterwards, a package named 'hermielab' will appear in your target > generated-sources > annotations folder. This contains all the components necessary to create and run a learning experiment together with a small demo experiment.

## step 6: Create and run the experiment
Create a new package called experiment and move the `Experiment`, `ApplicationAdapter`, `ApplicationInjector` and the 3 generated xml files from the hermielab package to this new package. This is to prevent the generated code being removed after you recompile the project.

A small explanation about the generated classes and components:
* Experiment is a dummy experiment. It will start a learning experiment with some pre-determined variables and print out the learned model to the console. The model will be printed in DOT format, to visualize DOT files, one can use tools such as GraphViz, JUNG or this [online viewer](http://www.webgraphviz.com/). For more information about experiments, please refer to //TODO
* ApplicationInjector is a component which makes sure all classes which are of interested to the experiment can be accessed at any point in time. For more information regarding Injectors, please refer to //TODO.
* The Adapter is a component which allows the Learner to communicate with our SUT. For more information about the adapter, please refer to //TODO.
* The checkers file contains information necessary for the checker. To see an example where the checker is needed, please try out //TODO.
* The experiments file contains all information regarding the experiments. Namely, it contains the experiment ID, which kind of automaton we're going to learn, which oracles are going to be used and the experiments input alphabet. 
* The mappings file contains information on how to map abstract symbols to concrete symbols and vice versa.

Now we're almost ready to perform the learning experiment, they're just a few manual tweaks necessary before we can start. Often the learning experiment requires a few manual additions before an experiment can be started.The `quitpushed()`, `rhythmPushed()` and `songPushed()` functions are lacking arguments. This is because in step 4 we didn't specify any parameters for these functions. Since ActionEvent argument doesn't affect the workings of the function at all, we can just use null as a parameter for now. 

Furthermore, Before we can actually invoke `start()` on `Main` at least one instance of the `Main` class has to be instantiated so we can retrieve it with the `instance.getClassInstance()` method. Add `new Main()` before `this.start0()` in the `start()` method of the `Adapter`. Lastly, add a `new Stage()` parameter to the start method and catch the exceptions it might throw.

## step 7: Set up a regression test
TBA

## step 8: Prove your player works correctly
TBA

## extra: Learn how to play a song (DFA)
