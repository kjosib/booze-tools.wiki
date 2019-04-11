MacroParse enables and promotes an advantageous way of working with (formal/computer) languages.

# Concept of Operations

* Separation of Concerns:   
You define a formal language in terms of lexical and syntactic structure. Semantic bindings are symbolic rather than specific bits of computer code, so that the very same grammar definition file can safely drive different applications, in different host (implementation) languages.

* The Documentation _IS_ the Code:   
Following the principles of [Literate Programming](http://http://www.literateprogramming.com/quotes_sa.html), formal-language definitions are embedded in an existing text-oriented document format (Markdown) which prioritizes presentation to people as well as easy preparation. You explain the meaning and purpose of your formal-language elements in human language, right in the actual definition rather than in some other document which may get out of sync with the code.

* Compile Once, Parse Everywhere:  
A formal-language definition is translated NOT to any particular host language, but into a compact [JSON](http://json.org/) document defining appropriate finite- and pushdown-automata. Any host language with a JSON reader library can import these in very little code. All that remains is a run-time for the automata: versions for different programming languages (or improvements to the Python version supplied with this module) are welcome donations.

# How to "compile" a formal-language definition:
Here is an example session, on a windows machine:
```
E:\tools>python -m boozetools.macroparse.compiler example\json.md
DFA has 33 states and 24 character classes, using 792 cells.
128 non-error cells, or 16.16%
Matrix compressed into 172 cells with at most 2 probes per character scanned.
GOTO table original size: 230
GOTO compact size: 53
Wrote automaton in JSON format to:
        example\json.automaton

E:\tools>type example\json.automaton
{"description":"MacroParse Automaton","version":[0,0,0],"source":"json.md","scanner":{"dfa".........
```
There are some additional flags and such. Invoke `python -m boozetools.macroparse.compiler` or `python -m boozetools.macroparse.compiler -h` for a quick/complete reference.

# Actually Writing (and using) Formal-Language Definitions:
Writing a MacroParse definition is best explained by example. So here are some instructive examples:

* Introductory Tutorial: [JSON Definition](https://github.com/kjosib/booze-tools/blob/master/example/json.md) and corresponding [Semantic Driver](https://github.com/kjosib/booze-tools/blob/master/example/macro_json.py)
* Dealing with precedence declarations: [Desk Calculator Definition](https://github.com/kjosib/booze-tools/blob/master/example/calculator.md) and corresponding [Semantic Driver](https://github.com/kjosib/booze-tools/blob/master/example/calculator.py)
* More About Scanner Start-Conditions: To be continued...

Automated tests (using Python's built-in `unittest` module) are [here](https://github.com/kjosib/booze-tools/blob/master/tests/test_examples.py).

The Desk Calculator example is fully operational if invoked as `py -m example.calculator` from the root of the project. The pedantic may note that it bypasses the JSON-document step and takes its automaton data directly from the `boozetools.macroparse.compiler` module: this shows how it could be done, if that's your pleasure. Indeed, you could save the automaton data in whatever format you like.
