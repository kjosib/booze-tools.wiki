# Quick-Start: How to define and invoke your scanner:

For a tutorial example, bring up [the `mini_json.py` example](/kjosib/booze-tools/blob/master/example/mini_json.py).

You build and use a miniscanner by:
1. Import the `miniscan` module.
1. Create a `miniscan.Definition()` object.
1. Use its pattern-defining methods like `.on(...)`, `.token(...)`, and `.token_map(...)` to specify your lexical analysis patterns and associated actions.
1. Named sub-expressions are defined using `.let(name, regex)` and they become available within regular expresions via `{curlybraces}`.
1. As a convenience, the `.condition(...)` method returns an object to simplify specifying several rules together for particular scan condition(s). It also happens to work as a context manager. (See below about scan conditions.)
1. Finally, the `.scan(text=...)` method provides an iterable of successive tokens. You'll need to consume them in order to advance the scanning process.

The `.install_rule` methods are for internal use: You should not need to use them directly,
but it may be instructive to see what calls them. If you want to look at the generated discrete
finite automaton, the `.get_dfa()` method will supply your needs.

# About Scan Conditions:
MiniScan supports the notion that different sub-languages may be active at any given point. These sub-languages may be
defined through the mechanism of scan-conditions, which are basically distinct collections of active rules.

There is an optional keyword parameter `condition` to the pattern-defining methods (`on`, `token`, etc.) which specifies which condition (or conditions, plural) that a given rule is meant to apply within. If a condition name hasn't been seen before, it will be invented.

The default scan condition is named `None` -- i.e. Python's null object. However, if you never give `None` any rules to work with, then it won't have a place in the resulting automaton and you'll need to specify the initial scan condition explicitly when you call `.scan(...)`.

# About Patterns and Actions:
Patterns are regular expressions describing the structure of lexemes (atomic units of meaning) in your language. The general syntax of regular expressions is widely documented on the web, but matters specific to the `miniscan` dialect are described in the MiniScan usage notes page.

You can define patterns and actions through the following `miniscan.Definition` methods:

* `@definition.on(pattern)` is a decorator. Use it on a function-of-one-argument. The argument will
be the scanner state (by convention, called `yy`) as of a successful match. The function can do whatever you like,
but its return value is ignored. In particular:
  * emit tokens by calling `yy.token(kind, semantic)`.
  * query the matched text with `.matched_text()`
  * switch among conditions/start-states with `.enter(...)`, `.push(...)`, and `.pop()` operations, or
  * give back any or all of the match using the `.less(...)` method.
* `definition.token(kind, pattern)` will call `yy.token(kind, yy.matched_text())`.
* `definition.token_map(kind, pattern, fn)` will call `yy.token(kind, fn(yy.matched_text()))`.
* `definition.ignore(pattern)` will recognize and skip over the pattern without emitting any tokens.
* That's all for now. It should make the vast majority of scanners relatively quick to write.

The `miniscan.Definition.scan` method provides a way to specify the initial scan condition, and also a kludge to keep a reference to an environment object in the scanner state for the duration of the scan.

# About Tokens:
When you emit tokens from the scanner, they will come out as a 2-tuple of _<kind, semantic>_ which is
suitable for the enclosed parsing subsystems such as described at [[MiniParse How To]]. If for some reason you only want, say, the token kind, just reprocess the yield of the scan with something like `[kind for kind, semantic in foo.scan(text)]`. Conversely, if you want to include location-tracking information, you can either handle it explicitly in your actions or wait for the next update; watch this space.