Charlie has in-built support for parsing, through a three-step model:

* Lexing: a string or input file is sequentialised into a sequence of _tokens_ (e.g., IDENTIFIER("myname"), OPENBRACKET, DECLARE, ...)
* Parsing: the tokens are turned into a parse tree
* Reading: the parse tree is turned into internal structures like terms and a TRS

(Parsing and reading _can_ be done in one go, but for the sake of modularity and code reusability, this is not recommended.)

Unlike common approaches, lexing and parsing are not done through parser generators like Antlr, but rather use an internal library (in the <tt>charlie.parser.lib</tt> package).  This has the advantages of not requiring the programmer to learn a separate language to do quite complicated things and offering full flexibility to for instance change the lexer halfway through a file, but does mean some things are harder than they would be in a traditional parser generator.

We will discuss how to use this package through the example of the basic "trs" format that has been used in competitions for some time (this parser is _not_ present in Charlie, since the format was extended, and we instead implement a parser that can handle both unsorted and many-sorted TRSs at the same time). This format is defined by:

    trs ::= (FORMAT higher-order) sort+ fun+ hrule+
    sort ::= (SORT IDENTIFIER )
    fun ::= (FUN IDENTIFIER type )
    type ::= IDENTIFIER | (-> type+ IDENTIFIER )
    term ::= IDENTIFIER | ( IDENTIFIER term+ ) | (LAMBDA (var+) term)
    var ::= (IDENTIFIER type )
    rule ::= (RULE term term)

Here, FORMAT, SORT, FUN, LAMBDA and RULE are keywords (and should be used uncapitalised); -> and ( and ) are all pre-defined as well, and for now let us say that IDENTIFIER is a nonempty string of characters in a-z, A-Z, 0-9, or any of ~ ! @ $ % ^ & * _ - + = < > . ? / that does not start with a digit. Whitespace is ignored. Any occurrence of ; starts a comment, which runs until the end of the line.

## Basic Lexing

The first step is to define a lexer.  A lexer reads a file or string, and turns it into a sequence of _tokens_: a token (<tt>charlie.parser.lib.Token</tt>) keeps track of a position in a file or string (e.g., append.trs:5:3), a token name (e.g., "IDENTIFIER") and the text that the token represents (e.g., "append").

It is worth noting that a lexer does _not_ read a whole file or string in one go: the text is read token by token, so there is never a long list of tokens in memory, and the programmer could make changes to the lexer after any given token).  When reading a file, there is never more than one line read into memory.

### Setting up the tokens

We start by setting up the tokens.  This is done by (a) creating a number of string constants identifying the names of the tokens we will use, and (b) defining a regular expression for each token. The possible components of regular expressions in Java are explained in https://docs.oracle.com/javase/8/docs/api/java/util/regex/Pattern.html .

In our example, we create the following file <tt>AriTokenData.java</tt>:


**TODO**: things to discuss:
* finishing the example
* explaining how regular expressions and the priorities between matching expressions work
* maybe: the fact that a regular expression cannot take more than one line (but also: we'll get around that later)
* setting up our initial string / file lexer
* LexerException

## Advanced lexing

**TODO**: things to discuss:
* Fixing the regular expression for -> to disallow ->a a an identifier
* Using the adapter pattern for flexibility
* How to manually update a lexer (for example: splitting a token by taking an infix token out of it)
* What's a ModeLexer and how do you use it
* Adding multiline tokens to our lexer
* Adding nested comments to our lexer
* Adding strings (including error tokens) to our lexer

## Parsing

**TODO**: things to discuss:
* what's an ErrorCollector and how does it work
* what's a ParsingStatus and how does it work
* charlie.parser.Parser and setting up our parser generator

## Reading
**TODO**: things to discuss:
* what's there
* how to finish our parser generator
