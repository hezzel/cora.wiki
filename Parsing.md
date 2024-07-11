# Parsing

Charlie has in-built support for parsing, through a three-step model:

* Lexing: a string or input file is sequentialised into a sequence of _tokens_ (e.g., IDENTIFIER("myname"), OPENBRACKET, DECLARE, ...)
* Parsing: the tokens are turned into a parse tree
* Reading: the parse tree is turned into internal structures like terms and a TRS

(Parsing and reading _can_ be done in one go, but for the sake of modularity and code reusability, this is not recommended.)

Unlike common approaches, lexing and parsing are not done through parser generators like Antlr, but rather use an internal library (in the <tt>charlie.parser.lib</tt> package).  This has the advantages of not requiring the programmer to learn a separate language to do quite complicated things and offering full flexibility to for instance change the lexer halfway through a file, but does mean some things are harder than they would be in a traditional parser generator.

We will discuss how to use this package through the example of the basic "trs" format that has been used in competitions for some time (this parser is _not_ present in Charlie, since the format was extended, and we instead implement a parser that can handle both unsorted and many-sorted TRSs at the same time). This format is defined by:

    trs      ::= [(VAR idlist)] (RULES rulelist) [(COMMENT string)]
    idlist   ::= ε | id idlist
    rulelist ::= ε | rule rulelist
    rule     ::= term -> term
    term     ::= id | id() | id(termlist)
    termlist ::= term | term, termlist

Here string is any sequence of characters and id is any nonempty sequence of characters not containing

    whitespace
    the characters (   )   "   ,   |   \
    the sequences ->   ==   COMMENT   VAR   RULES

## Basic Lexing

The first step is to define a lexer.  A lexer reads a file or string, and turns it into a sequence of _tokens_: a token (<tt>charlie.parser.lib.Token</tt>) keeps track of a position in a file or string (e.g., append.trs:5:3), a token name (e.g., "IDENTIFIER") and the text that the token represents (e.g., "append").

It is worth noting that a lexer does _not_ read a whole file or string in one go: the text is read token by token, so there is never a long list of tokens in memory, and the programmer could make changes to the lexer after any given token).  When reading a file, there is never more than one line read into memory.

**TODO**: things to discuss:
* regular expressions and the preference
* the fact that a regular expression cannot take more than one line (but also: we'll get around that later)
* setting up our initial TokenFinder and string / file lexer
* LexerException

## Parsing

**TODO**: things to discuss:
* what's an ErrorCollector and how does it work
* what's a ParsingStatus and how does it work
* charlie.parser.Parser and setting up our parser generator

## Reading
**TODO**: things to discuss:
* what's there
* how to finish our parser generator

## Extended lexing

**TODO**: things to discuss:
* Using the adapter pattern for flexibility
* How to manually update a lexer (for example: splitting a token by taking an infix token out of it)
* What's a ModeLexer and how do you use it
* Adding multiline tokens to our lexer
* Adding nested comments to our lexer
* Adding strings (including error tokens) to our lexer
