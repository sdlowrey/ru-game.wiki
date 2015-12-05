# Intro

The solution to every game is a word.  The word is a noun and can refer only to a general object.  To help the user find the solution by asking questions with yes/no answers, the word has attributes associated with it.  Predicates and conditionals in 

User input comes in the form of strings that represent questions or guesses. These strings need to be parsed and understood so that a response can be generated.  

In the _guess_ case, the string can be normalized and tokenized.  The list of tokens is then scanned for a word that matches the solution.

In the _ask_ case, the question can only take two forms: 

* Is it a CLASS?
** _Is it a plant?_
* Is it CORRELATIVE?
** Is it bigger than a house?

String pre-processing for questions includes basic grammatical tagging and chunking so that a logical predicate can be applied to the attribute set of the solution.
