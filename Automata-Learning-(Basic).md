# How do we actually generate models?
TODO: Zeg dat het nuttig is om iets van Automata Learning te weten 
To learn behavorial models, the Learning Setups HermieLab generates make use of a technique called Automata Learning. In this wiki, we will only summarise the basic concepts; a more detailed explanation and discussion can be found in [21].

In Automata Learning, models of a target system, often called  SUL (System Under Learning) are created by active interaction with these systems and reasoning about the observed output behavior. This is done by constructing queries, which are sequences of input symbols from an alphabet that represents actions executable on the SUL, and answering these queries by means of actual execution. [X]

//TODO: Image of Basic Learning Setup

A learning setup generally consists of a learner and a teacher. The leaner implements the learning algorithm that interrogates the teacher and reasons about the observed output. The teacher answers the learner. The teacher is either the SUL itself or more often an adapter to the SUL. This is because generally, the SUL has no interface to apply test cases for realizing queries. After each query, the program should reset to its original state (Very important, this is the cause of many "bugs").

The learned models are Finite State Machines (FSMs). Currently, HermieLab supports learning 2 kinds FSMs, namely Deterministic Finite Automatons (DFAs) and Mealy Machines. Finite state machines (also known as finite automata) have been around even before the inception of software engineering. [Y] Using finite state models in the design and testing of software and hardware has been long established and is considered a standard practice today. A good example of a model based test tool is Graphwalker (....), a tool used by Spotify to test it's desktop and web player (XXXX). A lot has been written on FSMs, instead of explaining everything here I suggest you check out X, Y or Z.