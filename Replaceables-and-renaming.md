A "replaceable" is the combined name for variables and meta-variables: the kinds of objects that can be substituted, and whose conceptual purpose is to stand in for something else.

In the practical reality of rewriting and the analysis TRSs, it is very common to copy variables around, or reason "modulo renaming of variables".  This is easy to do in the theory, but when done by a tool rather than a human, this often leads to rather ugly naming schemes (e.g., x14317) that make terms hard to oversee for humans -- not a problem when generating a machine proof, but much more so in interactive reasoning engines or even in human-readable proofs.

Hence, Charlie uses a setup that both allows variables to be easily replaced, and makes it possible to print them in a reasonably human-friendly way.  This setup is explained below.

## Kinds of replaceables

There are three kinds of replaceables in Charlie (as listed in the enum charlie.terms.replaceable.Replaceable.Kind)
* BASEVAR: basic variables.  These can be variables of any type, and are the most commonly used as they appear in all types of rewriting.
* BINDER: variables that are meant to be used as binder in a lambda, and free in the term below the lambda.  In the theory underlying Charlie, these are treated differently than basic variables, because they are never used in matching: typically, we require terms used in analysis to be _closed_ (that is, not freely containing any binder variables), and binders can only ever be free when analysing subterms
* METAVAR: meta-variables which take arguments.  These are only really used to define rules, and should typically not occur in normal terms.

Note: in most styles of rewriting, meta-variables are not used.  In first-order or applicative styles of rewriting, also binder variables are not used.

In Charlie, the only instances of Replaceable are defined in charlie.terms, and they can be created though the TermFactory.  It is not intended to create other instances of Replaceable, 

