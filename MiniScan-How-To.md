# Quick-Start: How to define and invoke your scanner:
You build and use a miniscanner by:
1. Import the `miniscan` module.
1. Create a `miniscan.Definition()` object.
1. Use its `.on(...)` method to specify your lexical analysis patterns and associated actions.
It's written for use as a decorator,
but you can "decorate" a string or `None` to get some convenient default behavior. (See the section on patterns and actions, below.)
1. Named sub-expressions are defined using `.let(name, regex)` and
they become available within regular expresions via `{curlybraces}`.
1. As a convenience, the `.condition(...)` method returns an object to simplify
specifying several rules together for particular scan condition(s). It also
happens to work as a context manager. (See below about scan conditions.)
1. Finally, the `.scan(text=...)` method provides an iterable of successive tokens. You'll need to consume them in order to advance the scanning process.

The `.install_rule` methods are for internal use: You should not need to use them directly,
but it may be instructive to see what calls them. If you want to look at the generated discrete
finite automaton, the `.get_dfa()` method will supply your needs.

# About Scan Conditions
MiniScan supports the notion that different sub-languages may be active at any given point. These sub-languages may be
defined through the mechanism of scan-conditions, which are basically distinct collections of active rules.

There is an optional keyword parameter to the `.on(...)` method which specifies which condition (or conditions, plural) that a given rule is meant to apply within. If a condition name hasn't been seen before, it will be invented.

The default scan condition is named `None` -- i.e. Python's null object. However, if you never give `None` any rules to work with, then it won't have a place in the resulting automaton and you'll need to specify the initial scan condition explicitly when you call `.scan(...)`.

# About Patterns and Actions
Patterns are regular expressions describing the structure of lexemes (atomic units of meaning) in your language. The general syntax of regular expressions is widely documented on the web, but matters specific to the `miniscan` dialect are described in the MiniScan usage notes page.

Each pattern is associated with a function-of-one-argument, which is the scanner state as of a
successful match. Whatever this function returns (except the `None` object) gets emitted from the scanner in its capacity as an iterator. (`None` is assumed to mean "ignore/skip this match".)

Out of the box, those scanner states support methods to:
* query the matched text with `.matched_text()`
* switch among conditions/start-states with `.enter(...)`, `.push(...)`, and `.pop()` operations, or
* give back any or all of the match using the `.less(...)` method.

The `miniscan.Definition.scan` method provides a way to store a reference to an environment in the scanner state object, and also a way to specify the initial scan condition.

Instead of decorating function, you can also do something like:
* `lexer.on(pattern)(None)`, then any matches of `pattern` will be skipped over without emitting anything from the scanner.
* `lexer.on(pattern)(aString)`, then the string and the match-text will made into a pair suitable as a token for the generic parse algorithm described at [[MiniParse How To]].
