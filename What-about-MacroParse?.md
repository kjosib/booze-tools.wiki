The "mini" modules connect Python callable-objects directly into the data structures used by the generic scanning and parsing algorithms. The direct connection between rules and code is perfect for many applications. However, there is another paradigm worthy of exploration.

# The Non-Starter:
One idea is simply to "pickle" the automatons as-generated. If it worked, this would be a mean efficiency hack.
* It is only an efficiency hack, which means it runs counter to the established priorities of the project.
* It does not work well enough, either: Python's inbuilt `pickle` module has very limited support for functions, and I do not wish to introduce dependencies just for an efficiency hack.

# The Detached Grammar:
Both word- and phrase-structure may be specified in a dedicated text file. Rather than directly including action-code in a particular programming language, actions could be given by "abstract messages" with associated natural-language denotational semantics.

This decoupling of grammar from code means a lot of nice things:
* Serialized automatons: You don't have to recompute them every time.
* Richer structure than `miniparse` can reasonably provide:
  * Embedded Actions (decorators only expect *one* function)
  * A limited form of inherited attributes connected with actions inside EBNF-style constructs.
* Application-neutrality: you can build both a compiler and a pretty-printer from the same grammar and know that they always remain in sync.
* Target-language neutrality: just implement the relevant general-purpose algorithms and some way to interpret the "messages".
* You have a literate reference to the word- and phrase-structure of your language, which can serve as its primary definition and perhaps even be typeset.


What about these "messages"? A word or two is probably sufficient, standing in for a function and perhaps a parameter. That leaves plenty of freedom to say what needs to be said without over-complicating the implementation.

# Is it efficient?
It certainly can be: a smidgen of preprocessing the messages (say, into bound-methods) and you're basically back to the scan-time or parse-time performance profile of not having serialized the automaton -- except that you don't have to compute the automaton up front.