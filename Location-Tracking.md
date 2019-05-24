A reasonable compiler must annotate symbols and expressions with the locations where they are defined or used. Conventionally we think of this as the line number and optionally also the column number. But: tracking line numbers in the scanner imposes a significant complexity penalty.

One common approach is to require the programmer to take particular care for every rule which can possibly match a newline to increment a counter. This approach is prone to error.

Another method is for the scanner's reader to track line endings automatically, as part of the match, regardless. This means adding additional conditional code to the inner loop, which would probably also slow things down.

Yet a third method analyzes the DFA to determine which rules could possibly match newline and then presumably the scanner algorithm usually only makes one conditional test per match and re-scans for newlines only if the match could possibly have contained any. Assuming the average match-length is much more than one character, this approach may save CPU cycles, and it's much more reliable than making the compiler-developer worry about it.

But: we already have the character-position within the file. It's a nice compact representation of location. If error reports are the exceptional case, and if you have a list of the locations of newlines, then a simply binary search gets you line-and-column quickly enough for practical purposes.

The natural solution separates these concerns: Either index the line-endings as you read the file or after the scan only if such an index turns out to be necessary. This is one of those "small inefficiencies" that should be ignored 99% of the time: in any realistic application, other concerns will dominate performance.

# Conclusion:

Error handling and response is an important independent concern which deserves its own first-class treatment in a reasonable compiler-development workbench. A good foundation for this shall be provided as a submodule within the `boozetools` package.
