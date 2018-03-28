# How do we actually generate models?

The Learning Setups HermieLab generates make use of a technique called Automata Learning to learn behavioral models.

In Automata Learning, models of a target system, often called  SUL (System Under Learning) are created by active interaction with these systems and reasoning about the observed output behavior. This is done by constructing queries, which are sequences of input symbols from an alphabet that represents actions executable on the SUL, and answering these queries by means of actual execution. [X]

//TODO: Image of Basic Learning Setup

A learning setup generally consists of a learner and a teacher. The leaner implements the learning algorithm that interrogates the teacher and reasons about the observed output. The teacher answers the learner. The teacher is either the SUL itself or more often an adapter to the SUL. This is because generally, the SUL has no interface to apply test cases for realizing queries. After each query, the program should reset to its original state (Very important, this is the cause of many "bugs").

The learned models are Finite State Machines (FSMs). Currently, HermieLab supports learning 2 kinds FSMs, namely DFAs and Mealy Machines. Finite state machines (also known as finite automata) have been around even before the inception of software engineering. [Y] Using finite state models in the design and testing of software and hardware has been long established and is considered a standard practice today. A good example of a model based test tool is Graphwalker (....), a tool used by Spotify to test it's desktop and web player (XXXX). A lot has been written on FSMs, instead of explaining everything here I suggest you check out X, Y or Z.

# Going a bit more in depth
//TODO: Image with equivilance and membership queries

The learning is done by the learner asking membership queries and equivalence queries to a teacher as to extract behavioral information and by successively refining its hypothesis automaton (the automaton which the learner believes models the SUL’s behavior) based on the answers. 

A membership query tests whether a sequence of input symbols is accepted by the SUL and what output is generated.

An equivalence query checks whether the tot nu toe gebouwde hypothesis automaton correctly represents the behaviour of the SUL and provides a counterexample if they are not equal. When they are equal, the learning procedure is successfully completed, and the generated model correctly describes the SUL’s behavior. 

A membership query tests whether a word is accepted by the target system, that is the word is in the target system’s automaton’s language. Membership queries have to be independent: two queries with the same word should always lead to the same state. An equivalence query checks the hypothesis automaton for language equivalence with respect to the system (i.e. the constructed automaton correctly represents the behaviour of the SUL) and provides a counterexample if they are not equal. When they are equal, the learning procedure is successfully completed, and the generated model correctly describes the SUL’s behavior. 

# Challanges in practical applications
There are 
