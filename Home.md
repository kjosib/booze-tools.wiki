# Welcome to the booze-tools wiki!

This will become the programming-language development workbench for the booze language project. Yes, there are other language tools out there, but this is a journey and I plan to enjoy the view.

For now there are two major components. Eventually there will be more. These are:

* MiniParse -- Provides LALR(1) and operator-precedence grammar facilities (like Lemon, YACC, or Bison).
* MiniScan -- Provides a DFA-based, backtracking, stateful scanner a'la Flex with a few extra goodies.

These operate within a Python environment. Also, they don't build and store tables for later use: they plug directly into the language through decorators (which can also be applied to other things for simple common cases).

Demonstration is found in the unit tests. They're not vast and imposing, but they exercise the interface.

No attempt is made to be the very highest performing, but:
* these do have some features not found in other such tools, and
* every effort is made to keep the code as simple and small as is reasonable.

The mini-parser can be instructed to build a table with various different start symbols; it will then allow the parse(...) call to specify the start-symbol of interest. This is used in the mini-scanner, which allows to name sub-expressions by parsing 'Regular', but an entire rule (including begin-of-line anchor and trailing context) by parsing the main symbol 'Pattern'. In your application, you might want to be able to parse a specific sub-phrase of a larger language.

The mini-scanner also supports:
* rule ranks, which can override the general leftmost-longest heuristic and yield a shorter match that ranks higher.
* intersection of character classes: [A-Z&&^AEIOU] is the upper-case consonants.
* perl-style counted repetitions. For example, one of the regex scanning rules is (effectively) '\\\\U{hex}{8}', which gets interpreted as a 32-bit Unicode codepoint reference.
* named subexpressions. If the subexpression is a character class, it may be referred to inside another character class.
* Unicode input.

Known Caveats:
* Variable-Stem Variable-Trailing-Context is not presently supported. It could be done, but it's somewhat involved and seems an unlikely case in practice.
* Precedence declarations are highest-first, which makes more sense to me than the YACC/BISON style of lowest-first. This could be made configurable if there is demand.
* The dot in a regular expression is interpreted not to match vertical whitespace, and similar for the upper-case shorthands such as \D or \W. However, the express complement of a character class, such as [^aeiou], will absolutely match vertical whitespace, as will \s. Additionally, the shorthand \R is designated as universal-newline, and the named-reference {ALL} means absolutely any character whatsoever.
* It would be nice to be able to plug in the Unicode character class definitions (either narrow or full) into the set of preloaded character classes. (There is a parameter for this, but it doesn't do anything good yet.)
