# Welcome to the booze-tools wiki!

As mentioned on the `readme.md` file, booze-tools is a set of language-processing tools.

At the moment, these are `miniscan` for lexical analysis and `miniparse` for context-free language recognition.

# `miniscan` 

MiniScan makes scanners: these analyze text into the basic lexical units like words, numbers, and punctuation.
MiniScan definitions associate a set of patterns (regular expressions) with corresponding actions to perform.

The mini-scanner also supports:
* Rule ranks, which can override the general leftmost-longest heuristic and yield a shorter match that ranks higher.
    * For example, `foo` at rank 1 preempts `[a-z]+` at (default) rank 0 for input `foobar`.
* Intersection of character classes: 
    * For example, `[A-Z&&^AEIOU]` matches an upper-case consonant.
* Perl-style counted repetitions.
    * For example,  `{hex}{4,8}` matches anywhere between a 16 and 32-bit hexadecimal numeral.
* Named subexpressions.
    * If the subexpression is a character class, it may be referred to inside another character class.
* Unicode input.

The MiniScan how-to page explains in detail how to get set up and working with the mini-scanner.
The MiniScan usage notes page covers the regular expression dialect and limitations.

# `miniparse`
This is your basic LALR(1) parser accepting BNF rules, with one key extra-fancy feature:
* You can have more than one "start" symbol within a single grammar, and select among them at parse time.

In your application, you might want to be able to parse specific sub-phrases of a larger language without having to duplicate (parts of) the grammar. There is real application of this feature in the way the `miniscan` module grapples with named sub-expressions, which may not contain anchors but otherwise run the gamut of regular expressions.

The `miniparse` how-to page contains further detail.

# Examples:
For a complete, functional, working, tested example, please see the `example` folder, and in particular the file `JSON.py` therein defined. To see it in action, look in `tests/test_examples.py`.