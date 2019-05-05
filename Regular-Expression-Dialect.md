A general reference to regular expressions may be found with a web search. Here are some of the dialectical features of MiniScan and MacroParse (which both use the same regex analysis grammar):
* `z{4}` - same as `zzzz`
* `x{2,5}` - same as `xxx?x?x?`
* `y{3,}` - same as `yyyy*`
* `.` -- same as `{DOT}` - Match any character **other than** vertical whitespace
* `\s` - Match any whitespace character, **including** vertical whitespace
* `{ANY}` - Match any character at all, including vertical whitespace
* `{foo}` - Match named sub-expression `foo` as defined in earlier:  
In MiniScan, by a call to `.let('foo', r'some-expression')`.  
In a MacroParse document, using the `Definitions` header.  
Also, a fair number of these are predefined, such as POSIX classes like `{alpha}`, `{digit}`, `{alnum}`, `{xdigit}` (List cribbed from [here](https://www.regular-expressions.info/posixbrackets.html)), and the entire set of ASCII non-printing characters according to their standard abbreviations in upper case as [listed here](http://www.asciitable.com/).
* `[{upper}xyz]` - Any upper-case English letter, or the lower-case x, y, or z. (A named sub-expression which is only a character class may be used inside another character class.)
* `[\d\s]` - Any digit or space character (including newline).
* `[{foo}&&{alpha}]` - Match any member of class `foo` which is also an English letter.
* `[{alpha}&&^AEIOUaeiou]` - Match an English Consonant. 
* `\xAB` - Match character #111 (decimal)
* `\uABCD` - Match Unicode codepoint 0xABCD
* `\UABCD1234` - Match extended 32-bit Unicode code point.
* `\d`, `\l`, `\w`, `\s`, `\h` -- Respectively digits, letters, "word-characters", whitespace (including vertical), and horizontal-whitespace (including backspace).
* `\D`, `\L`, `\W`, `\S`, `\H` -- almost-complements of the above: excluding vertical whitespace in every case. (use, for instance, `[^\d]` if you want true-complement of `\d`.
* `\a`, `\b`, `\t`, `\n`, `\v`, `\f`, `\r` -- Control codes 7-13: BEL, BS, TAB, NL, VT, FF, CR
* `\0` -- nul character
* `\e` -- Escape character (#27)
* `\cX` -- Control X (so, for instance, `\cj` is the same as `\n`, and `\c@` is the same as \x00.)
* `\R` -- Universal newline, so any of `\n`, `\r`, or `\r\n` to support Unix, Apple, and Dos line endings.

The following anchors may apply to whole patterns but cannot be used in a named subpattern:
* `R/S` - Match an R, but only if an S comes next in the input -- but see limitations.
* `^R`  - Match an R at the beginning of a line.
* `^^R` - Match an R NOT at the beginning of a line.
* `R$` - Match an R at the end of a line, which also includes end-of-file even if not terminated by a newline.
* `<<EOF>>` - Match "end-of-file". The scan instance's `.matched_text()` will be empty in this case.
* `foobar<<EOF>>` - Match `foobar` at the end of the file.
* `foobar/baz<<EOF>>` - Match `foobar` only if it precedes `baz` at the end of the file.
* The `<<EOF>>` incantation only means "end-of-file" at the end of a pattern. You want to match those specific characters? Put them in parentheses or something.

# Limitations
Like any DFA-based scanner, MiniScan doesn't deal with back-references, group capture, or balanced braces.
Also, the trailing-context feature is a bit different from FLEX:
* it understands that `foo*/bar|qux` has a fixed-length trailing context,
* it can deal with `foo/bar(fly|rista)`, but
* `foo*/bar(fly|rista)` has variable-length on both sides of the slash: this is not supported at this time.
* In a Dos-pattern text (with CR-LF line endings) the begin- and end-line anchors are both true between the two halves of the line-termination sequence. There's not much you can do about this except convert line endings before scanning.

# Ideas for enhancement
* It would be nice to be able to plug in the Unicode character class definitions (either narrow or full) into the set of preloaded character classes. (There is a parameter for this, but it doesn't do anything good yet.)
* The begin-of-line test is but one possible leading context, and it's hard-coded in the scan algorithm. Arbitrary regular leading-context assertions could possibly be done as a separate and presumably much smaller DFA.
* It might be nice to have an ignore-case modifier on a pattern, part thereof, or even an entire scan condition. There are a few different possible approaches to this.
* It is occasionally nice to be able to scan one lexeme and then emit multiple tokens based on some further analysis. One use case is indent-grammars, where you have to keep a stack of indentation depths to determine how many scopes you've just exited. Again, there are several valid ways.