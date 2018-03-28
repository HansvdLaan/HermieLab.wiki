# How do we actually generate models?

The Learning Setups HermieLab generates make use of a technique called Automata Learning to learn models describing the behavior of your program. 

In Automata Learning, models of a target system, often called  SUL (System Under Learning) are created by active interaction with these systems and reasoning about the observed output behavior. This is done by constructing queries, which are sequences of input symbols from an alphabet that represents actions executable on the SUL, and answering these queries by means of actual execution. [X]

//TODO: Image of Basic Learning Setup

A learning setup generally consists of a learner and a teacher. The leaner implements the learning algorithm that interrogates the teacher and reasons about the observed output. The teacher answers the learner. The teacher is either the SUL itself or more often an adapter to the SUL. This is because generally, the SUL has no interface to apply test cases for realizing queries. It's very important that after each query, the program resets to it's original state.

# Going a bit more in depth
The learning is done by the learner asking membership queries and equivalence queries to a teacher as to extract behavioural information and by successively refining its hypothesis automaton (the automaton which the learner believes models the SUL’s behaviour), such as a DFA or a mealy machine, based on the answers. A membership query tests whether a word is accepted by the target system, that is the word is in the target system’s automaton’s language. Membership queries have to be independent: two queries with the same word should always lead to the same state. An equivalence query checks the hypothesis automaton for language equivalence with respect to the system (i.e. the constructed automaton correctly represents the behaviour of the SUL) and provides a counterexample if they are not equal. When they are equal, the learning procedure is successfully completed, and the generated model correctly describes the SUL’s behaviour. 

# Challanges in practical applications
There are 
