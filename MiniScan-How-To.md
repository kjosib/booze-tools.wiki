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
1. Finally, the `.scan(text=...)` method provides an iterable of successive tokens.

The `.install_rule` methods are for internal use: You should not need to use them directly,
but it may be instructive to see what calls them. If you want to look at the generated discrete
finite automaton, the `.get_dfa()` method will supply your needs.

# About Patterns and Actions


# About Scan Conditions



