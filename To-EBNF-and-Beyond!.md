The "enhanced" of "enhanced Backus-Naur form" mainly buys concise syntax for optional and repetition constructs: these occur all over the place in real applications and plain BNF is notoriously wordy because of them.

EBNF is nice this way, but it still isn't perfect. Often the real desire is to say "comma-separated-list-of-<foo>" and have the resulting parse tree sort of do-the-right-thing.

In one common variant of EBNF, you might write:
```
list -> (element ( COMMA element )* COMMA? )?
```
But imagine the parse tree that specifies: You're going to get a null, or a first-element and separate list of zero-or-more successors. The parse tree you probably want (corresponding to the intended semantics) is just the whole list (possibly empty) in one piece.

What if we defined a couple of macros (using a hypothetical syntax):
```
list-of(foo sep) -> :empty_list
 | non-empty-list-of(foo sep)
 | .non-empty-list-of(foo sep) sep

non-empty-list-of(foo sep) -> foo :singleton
 | .non-empty-list-of(foo sep) sep .foo :append
```

Then, assuming the macro substitution is sensible, then anywhere in the grammar, we could have a `list-of(element COMMA)` and everything just magically works. Yes, this does mean the `empty_list`, `singleton`, and `append` messages need to be defined in some sufficiently-generic way, but this is not unlikely.

And indeed this is exactly what MacroParse does. You can see it at work in the [JSON example](https://github.com/kjosib/booze-tools/blob/master/example/json.md).

With a macro facility like this, I don't believe traditional EBNF structures would be missed.