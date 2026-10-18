# 1. Types

## 1.1. Definition

The type system in Charlie considers _polymorphic data types_.  This is defined as follows.  We assume given a set SORTS of _sort constructors_, each with an arity: an integer ≥ 0.  We also assume given a possibly infinite set of _type variables_ TYPEVARS.  Then the set TYPES of all types is inductively defined as follows:

* every element of TYPEVARS is a type
* if c ∈ S has arity n, and σ1,...,σn are all types, then c(σ1,...,σn) is a type (such a type is called a _sort_, and also called a _base type_ if n = 0, or a _data type_ if n > 0)
* if σ and τ are types, then σ → τ is a type (such a type is called an _arrow type)

We say that a type is:

* _simple_ if it is built exclusively from base types and the arrow constructor (i.e., no type variables or sort constructors with arity > 0) are used in its construction)
* _monomorphic_ if it is built without type variables

### In Charlie

Types are defined in charlie.types.Type.  This is a sealed interface to allow for pattern matching; e.g.:

```
int len = switch(type) {
  case Base(String name) -> 0;
  case Data(String name, FixedList<Type> args) -> args.size();
  case Arrow(Type left, Type right) -> 2;
  case TVar(String name) -> 0;
}
```

Alternatively (and perhaps more practically in many applications), one can inspect types using functions such as:

* ```Type::isBaseType()```, ```Type::isArrowType()```, ```Type::isDataType()```, ```Type::isVariableType()```, ```Type::isSort()```
* ```Type::queryNumberSubtypes()``` and ```Type::querySubtype(int index)``` to get subtypes (warning: subtypes are counted from 1, so for instance if type is σ → τ then ```type.querySubtype(1)``` returns σ and ```type.querySubtype(2)``` returns τ.
* ```Type::isSimple()```, ```Type::isMonomorphic()``` and ```Type::isZeroSort()``` (this latter function checks that no arrows and type variables occur in it)

Types can best be created through charlie.types.TypeFactory.  (We recommend reading through the file to see the available methods and their comments.)

All types are immutable, so can be copied around as needed.

## 1.2. Notation

We usually omit the brackets on a base type (i.e., we just write c instead of c()).

The type arrow is right-associative, so σ → τ → ρ should be read as σ → (τ → ρ).  Note that all types can be written as σ1 → ... → σn → τ where τ is either a sort or a type variable (and n ≥ 0). We call n the _arity_ of this type.

### In Charlie

If type is σ1 → ... → σn → τ with τ not an arrow type, then

* ```type.queryArity()``` returns n
* ```type.queryOutputType()``` returns τ

Types can be printed using charlie.types.TypePrinter or any class inheriting it; by default, the above notation will be used, but it is possible to write classes inheriting TypePrinter that deviate from this.

### Printing types in Charlie

_Warning:_ the default Type::toString() function is meant for debugging and unit testing, and should not be used when printing to users! Users may use a variety of output styles (e.g. a bash window or html output), and each of these ways may require a different style of printing. In particular the way the arrow should be printed can vary greatly (e.g., whether we should use Unicode, an arrow "->" or something that does _not_ contain > for use in HTML output).

Instead, outputting a type to the user should be done using an instance of TypePrinter; at the start of the program you can then choose an appropriate TypePrinter based on user preferences.  If you are using an instance of charlie.printer.Printer, it is set up directly with a suitable TypePrinter for the style of printing you are using.

If the default toString() functionality is problematic, you can change the default TypePrinter that is used to generate it, by setting TypePrinter.DEBUGPRINTER to some other instance of TypePrinter at the start of program execution or a unit test. In the case of unit tests, do set it back afterwards, though, since a lot of unit tests assume the default implementating, so changing the DEBUGPRINTER will cause a lot of tests to fail.

## 1.3. Type order

The _order_ of a type is recursively defined as follows:

* order(ι) = 0 for ι a base type
* order(c(σ1,...,σn)) = max(order(σ1),...,order(σn))
* order(σ → τ) = max(order(σ)+1, order(τ))
* order($α) = ∞ for $α a type variable

### In Charlie

The type order of a type can be queried using ```Type::queryTypeOrder()```.  However, instead of infinity this method returns INTEGER.MAX_VALUE for any non-monomorphic type.

## 1.4. Type substitutions

A _type substitution_ is a partial function from TYPEVARS to TYPES.  A type substitution subst is applied to a type by replacing each occurrence of a variable in its domain, by the corresponding value.

So for example, for a type σ = c($a, $b) → $a, with $a and $b type variables, and a substitution subst = [$a := Int, $c := List -> Bool], applying subst to σ yields c(Int, $b) → Int.  We say that this new type is an _instance_ of σ.

### In Charlie

To find the type variables that occur in a given type, use ```type.getTypeVariables()``` .  Alternatively, to add them to an existing (mutable) Set<TVar>, use: ```type.storeTypeVariables(set)```

Type substitutions are _not_ implemented in the types package: instead, there are two interfaces:
* ```Type.ISubstitution { public Type get(TVar alpha); }``` Here, the ```get``` method should return a type for variables in the domain, and null for variables not in the domain.  This can easily be implemented by a simple wrapper around a Map<TVar,Type>, or you could use ```charlie.substitution.MutableSubstitution``` (or ```charlie.substitution.Substitution.of(...)```)
* ```Type.MSubstitution extends ISubstitution { public boolean extend(TVar key, Type v); }```  This is an extension of ```ISubstitution``` that allows the substitution to be extended by adding type variables to its domain that were not previously in it.  The method ```extend```, when given a key that is not yet in its domain, should extend the substitution to include the mapping ```key:=v``` and return true.  It is not relevant what happens when ```extend``` is called with a key that _is_ already in the domain, since this will never happen.

To apply a type substitution to a type, use: ```type.substitute(ISubstitution subst)``` . To find out if there is a type substitution subst so that applying subst to typea would yield typeb, use: ```typea.match(typeb, MSubstitution subst)``` .

## 1.5. Final implementation notes regarding types

Sort constructors are defined by their (String) name. So, in theory they are not restrained by the set SORTS, and there can be infinitely many; moreover, sort constructors do not carry an arity so it is possible to create both c(a) and c(a,b) (for instance). Instead, it is the responsibility of the classes creating or using types to ensure that sort constructors are used consistently. This is for instance done in the TRS module.

Type variables are also defined by their (String) name, and are always printed with $ in front of their name. Within the Cora parser and output, the $ is what distinguishes type variables from base types, so in principle base types that start with a $ should never be created (although it is permitted for instance for the sake of error handling).

# 2. Terms

## 2.1. Definition

To define _terms_, we assume given the following disjoint sets:
* SYMBOLS of function symbol names (notation: f in SYMBOLS)
* BINDERS of binders, each binder equipped with a type (notation: x :: type in BINDERS)
* METAVARS of meta-variables, each meta-variable equipped both with a type, and an arity with 0 ≤ arity ≤ arity(type) (notation: x :: (k, σ1 → ... → σk → τ) in METAVARS)

We also define the set NONBVARS := { x :: type | x :: (0,type) in METAVARS } of _non-binder variables_: meta-variables of arity 0.

The set of polymorphic terms is now defined as the set of all expressions s such that s :: σ can be derived for some σ in TYPES using the following clauses:
* [**function symbol**] if f ∈ SYMBOLS and σ ∈ TYPES, then f_σ :: σ (f_σ is a _function symbol_, also known as a _constant_)
* [**binder**] if x :: σ ∈ BINDERS, then x :: σ (x is a _binder variable_)
* [**non-binder variable**] if x :: σ ∈ NONBVARS, then x :: σ (x is a _non-binder variable_, or a _nullary meta-application_)
* [**application**] if s :: σ_1 → ... → σ_n → τ with s not an application (that is, s not of the form h(q_1,...,q_k) with k > 0), and t_1 :: σ_1, ..., t_n :: σ_n, then s(t_1,...,t_n) :: τ (s(t_1,...,t_n) is an _application_)
* [**abstraction**] if x :: σ ∈ BINDERS and s :: τ then λx.s :: σ → τ (λx.s is an _abstraction_)
* [**meta-application**] if Z :: (k, σ_1 → ... → σ_k → τ) ∈ METAVARS with k ≥ 1, and s_i :: σ_i for 1 ≤ i ≤ n, then Z⟨s_1,...,s_k⟩ :: τ (Z⟨s_1,...,s_k⟩ is a _higher meta-application_)

If s :: σ then we say that the type of s is σ; it is clear from this definition that every term has a unique type.

### Variables and meta-variables

We define the set VARIABLES := BINDERS ∪ NONBVARS, and say that a term is a _variable_ if it is either a binder variable or a non-binder variable.

We call meta-variables Z either _non-binder variables_ (if Z has arity 0) or _higher meta-variables_ (if Z has arity > 0).

A term is a _meta-application_ if it is either a higher meta-application Z⟨s_1,...,s_k⟩ with k > 0, or a non-binder variable, which may be denoted x[] as well.  Hence, every meta-application has the form Z⟨s_1,...,s_k⟩ with k ≥ 0.

Binders and meta-variables serve different purposes, with binders used in abstractions, and meta-variables used for matching. In many forms of term rewriting, meta-variables with arity > 0 are not considered, so in those cases we only have variables.

### Functional notation

If we allow n to be 0, every term can be uniquely written in the form h(s_1,...,s_n) where h is not an application; that is, h is a variable, function symbol, abstraction or meta-application.  In documentation both here and inside Cora, we will often implicitly use this notation.

### In Charlie

#### The Term interface

Terms themselves are defined in charlie.terms.Term. You can recognise the term structure through methods:
* ```Term::isConstant()``` returns whether the term is a function symbol f_σ; if so, you can cast the term to the FunctionSymbol interface using ```Term::queryRoot()```.
* ```Term::isVariable()``` returns whether the term is a variable x; if so, you can cast the term to the Variable interface using ```Term::queryVariable()```, which can then be used to query if it is a binder or not (```Variable::isBinderVariable()```).
* ```Term::isApplication()``` returns whether the term is an application h(s_1,...,s_n) with n > 0 and h not an application; if so, you can obtain the head h using ```Term::queryHead()```, argument i using ```Term::queryArgument(i)``` (with 1 ≤ i ≤ n), and query the number n through ```Term::queryNumberArguments()```. Alternatively, you can get [s_1,...,s_n] in an ArrayList using ```Term::listArguments()```, but this does cause a new list to be allocated so is likely less suitable for efficient iteration.
* ```Term::queryAbstraction()``` returns whether the term is an abstraction λx.t; if so, you can obtain the binder x (cast to the Variable interface) through ```Term::queryVariable()``` and the subterm t through ```Term::queryAbstractionSubterm()```.
* ```Term::isMetaApplication()``` returns whether the term is a meta-application F⟨s_1,...,s_k⟩ with n ≥ 0 (so this includes both higher meta-applications and non-binder variables); if so, you can obtain the meta-variable (cast to the MetaVariable interface) through ```Term::queryMetaVariable()```, argument s_i using ```Term::queryMetaArgument(i)``` (with 1 ≤ i ≤ k), and query the number k through ```Term::queryNumberMetaArguments()```. Alternatively, you can get [s_1,...,s_k] in an ArrayList using ```Term::listMetaArguments()```, but this does cause a new list to be allocated so is likely less suitable for efficient iteration.

If you call some of these query methods on a Term of a kind that does not define them (e.g., calling queryRoot() on a variable), then usually an ```InappropriatePatternDataException``` is thrown -- so always check the kind of term first before querying its components.  The main exceptions are that queryNumberArguments() and queryNumberMetaArguments() can be called on all kinds of terms (and just return 0 when not called on an application or meta-application respectively), and that calling any of the query methods other than ```queryArgument``` on an application causes the call to be forwarded to the head.  For example, calling queryRoot() on an application f(s_1,...s_n) returns f, and calling queryVariable() on (λx.s)(t_1,...,t_n) returns x.

You can query the type of a term using ```Term::queryType()```.

#### FunctionSymbol interface

A FunctionSymbol is simply a Term of the form f_σ. Aside from all the Term functionality, function symbols can be queried for their name (```FunctionSymbol::queryName()```) and the arity of their type (```FunctionSymbol::queryArity()```).

FunctionSymbol is a separate interface that can be inherited by special kinds of constants that should be treated differently.  Hence, a function symbol also carries a "special" field, for a string that indicates a special purpose for the symbol (```FunctionSymbol::querySpecial()```). By default, function symbols have an empty "special" field, but for instance during analysis you may wish to create a new symbol with the same name as an existing symbol but marked as "DPSymbol" or something similar. Also theory symbols, which will be discussed later on, carry their own special field.

Two function symbols are equal to each other if and only if their name, type _and_ special field are all equal.

#### The Variable and MetaVariable interface, and Replaceable

Variables and meta-variables are collectively called _replaceables_.  While all _variables_ are terms, meta-variables of arity > 0 are not -- yet there are applications which want to treat them in the same way (in particular substitutions, which will be discussed elsewhere in the wiki).

Hence, the interface charlie.terms.replaceable.Replaceable serves as a shared inherit for both Variable and MetaVariable. All Replaceables can be queried for their kind through ``Replaceable::queryReplaceableKind()```:
* Replaceable.Kind.BINDER: an element of BINDERS
* Replaceable.Kind.BASEVAR: an element of NONBVARS, so a meta-variable of arity 0
* Replaceable.Kind.METAVAR: a meta-variable of arity > 0

All replaceables have a type, an arity (binders have arity 0), and a default name, which can be queried using ```Replaceable::queryType()```, ```Replaceable::queryArity()```, and ```Replaceable::queryName()```. (Please note: _it is not guaranteed that the replaceable will be printed using that name!_ During printing, replaceables are routinely renamed, which is handled through charlie.terms.replaceable.Renaming, but that's a subject for a different wiki page.) All Replaceables are also comparable, and can therefore easily be used in for instance TreeMap domains.

Each Replaceable object uniquely defines that particular replaceable, and cannot be recreated; if you want multiple copies of the same Replaceable, just copy the pointer along (they're all necessarily immutable objects, so this is safe).

Note that the Replaceable interface is meant to be used in situations where shared functionality of variables and meta-variables is needed (e.g., in substitutions, as we will see later), and should not be implemented by anything other than the existing implementations in the charlie.terms package.

The ```Variable``` interface (which covers both binder and non-binder variables) simply combines the Term and Replaceable interfaces, but also defines a method ```Variable::isBinderVariable()``` to quickly check if a Variable is in the BINDERS set.

The ```MetaVariable``` interface (which covers meta-variables of arity ≥ 0, so also includes non-binder variables) simply extends Replaceable, but also adds convenient functionality to query the types in a different form: for a meta-variable Z :: (k, σ_1 → ... → σ_k → τ), ```MetaVariable::queryInputType(i)``` will return the Type σ_i, and ```MetaVariable::queryOutputType()``` will return τ.

#### TermFactory

Building terms (including function symbols and variables) can be done using charlie.terms.TermFactory.  The most relevant functions are:

* ```static FunctionSymbol TermFactory.createConstant(String f, Type σ)```: creates a function symbol f_σ, with special field set to ""
* ```static Variable TermFactory.createBinder(String x, Type σ)```: creates a _binder_ variable type σ and default name x
* ```static Variable TermFactory.createVar(String x, Type σ)```: creates a _non-binder_ variable with type σ and default name x
* ```static MetaVariable TermFactory.createMetaVar(String Z, Type σ, int k)```: creates a _meta-variable_ with type σ, arity k and default name Z; note that if k = 0, this returns the same object as TermFactory.createVar(Z, σ); otherwise the result is not a Term
* ```static Term createApp(Term head, List<Term> args)```: creates an application head(args_1,...,args_n).  If head is already an application s(t_1,...,t_k), then this instead creates s(t_1,...,t_k,args_1,...,args_n).  If head does not have a type σ_1 → ... → σ_n → τ where args_i :: σ_i, then a TypingException is thrown.
* ```static Term createAbstraction(Variable x, Term t)```: creates an abstraction λx.t.  Note that x is required to be a _binder_ variable (but there is no separate interface for this).
* ```static Term createMeta(MetaVariable Z, List<Term> args)```: creates the meta-application Z⟨args_1,...,args_k⟩, provided the arity of Z is indeed k, and Z has a type σ_1 → ... → σ_k → τ with each args_i :: σ_i.  If either restriction is not the case, a TypingException is thrown.

There are several other convenience functions to create terms; for example ```TermFactory.createApp(Term head, Term arg1, Term arg2)``` (which is especially useful in unit testing). If you are regularly constructing Terms, it is advised to read through the TermFactory to know all available options.

## 2.2 Properties and functions

When analysing terms, we often distinguish terms with specific properties, and use information about a term like the set of variables that occurs in it.

### Different kinds of terms

Different forms of term rewriting (e.g., first-order rewriting, applicative rewriting) think of term construction differently.  In particular, using the fact that every term can be written in a form h(s_1,...,s_n), it is often useful to distinguish term kind based on the head term h:

* A _functional term_ is a term of the form f_σ(s_1,...,s_n) with n ≥ 0.  That is, it is a constant or application whose head is a constant.  We call f_σ its _root_.
* A _varterm_ is a term of the form x(s_1,...,s_n) with x a variable (whether binder or non-binder variable).
* A _beta-redex_ is a term of the form (λx.t)(s_0,...,s_n); hence, a term (λx.t)(u_1,...,u_k) is an abstraction if k = 0 and a beta-redex if k > 0.
* A _meta-application application_ is a term of the form Z⟨t_1,...,t_k⟩(s_1,...,s_n) with k ≥ 0, n ≥ 0. However, we rarely refer to such terms explicitly because there are few examples where we do not have either k = 0 (making this a varterm) or n = 0 (making it a meta-application).  The primary reason why this still needs to be supported in analysis is because such terms might occur during program transformations.

### Restricted terms

The definition of terms is deliberately broad, to support a rather liberal kind of higher-order rewriting; for example, in most other works, what we call "terms" would be referred to as _metaterms_, with the word terms referring to what we will call "true terms".  We now consider some common limitations.

* A _true term_ is a term that does not contain meta-variables of arity > 0.  That it, it is a term constructed without using [**meta-application**]; or put differently, using only [**function symbol**], [**binder**], [**non-binder variable**], [**application**] and [**abstraction**]. 
* A _semi-pattern_ is a term where the arguments to a meta-application are all distinct binder variables.  That is, it is a term constructed using [**function symbol**], [**binder**], [**non-binder variable**], [**abstraction**] and the new clause:
  * [**meta-pattern**] if Z :: (k, σ_1 → ... → σ_k → τ) ∈ METAVARS with k > 0, and x_i :: σ_i ∈ BINDERS for 1 ≤ i ≤ k, and all x_i are distinct, then Z[x_1,...,x_n] :: τ
* A _pattern_ is a semi-pattern where meta-applications and abstractions do not occur at the head of an application.  That is, a pattern is a term constructed using [**function symbol**], [**binder**], [**non-binder variable**], [**abstraction**], [**meta-pattern**], and the new clause:
  * [**pattern application**] if s :: σ_1 → ... → σ_n → τ with s a function symbol or binder, and t_1 :: σ_1, ..., t_n :: σ_n, then s(t_1,...,t_n) :: τ
* An _applicative term_ does not use higher meta-applications or binders. (Note that this limitation also excludes abstractions.)  That is, an applicative term is constructed using [**function symbol**], [**non-binder variable**] and [**application**].
* Hence, an _applicative pattern_ is either a non-binder variable or a functional term whose arguments are all patterns again.
* A _first-order term_ is a applicative pattern of type order 0, whose immediate arguments are also first-order terms.  That is, an applicative term is constructed using the two clauses:
  * [**fovar**] if x :: ι ∈ NONBVARS and order(ι) = 0
  * [**forfunc**] if f ∈ SYMBOLS and ι ∈ TYPES and order(ι) = 0, and s_1 :: σ_1, ..., s_m :: σ_m, then f_{σ_1 → ... → σ_m → ι}(s_1,...,s_m) :: ι

### Replaceables in a term

In many forms of analysis it is relevant which variables and meta-variables appear in a term.  For a term s, we define FMV(s) as the set of all meta-variables that occur in it.  We define FV(s) as the set of _free_ variables that occur in it (that is, unbound by a lambda); formally, that is:

* FV(f_σ) = { }
* FV(x) = { x } for x :: σ ∈ BINDERS ∪ NONBVARS
* FV(h(s_1,...,s_n)) = FV(h) ∪ FV(s_1) ∪ ... ∪ FV(s_n)
* FV(λx.s) = FV(s) \ { x } ← note that this is the case that ensures that variables that only occur bound by a lambda are not counted
* FV(Z⟨s_1,...,s_k⟩) = FV(s_1) ∪ ... FV(s_k) if k > 0

We define TVar(s) as the set of type variables that occur in s, whether in the subscript σ of some function symbol f_σ, or in the type of a variable or meta-variable.

We say that a term s is:

* _ground_ if both FV(s) and FMV(s) are empty
* _closed_ if FV(s) contains only non-binder variables
* _monomorphic_ if TVar(s) is empty.
* _linear_ if no meta-variable occurs more than once in it (this includes variables in NONBVARS)

### In Charlie

The additional term shapes can be checked and decomposed as follows:
* ```Term::isFunctionalTerm()``` returns whether the term is a functional term f_σ(s_1,...,s_n); if so, ```Term::queryRoot()``` returns its root symbol f_σ, ```Term::queryNumberArguments()``` returns n, and for 1 ≤ i ≤ n, ```Term::queryArgument(i)``` returns s_i.
* ```Term::isVarTerm()``` returns whether the term is a varterm x(s_1,...,s_n); if so, ```Term::queryVariable()``` returns its variable x, and ```Term::queryNumberArguments()```, ```Term::queryArgument(i)``` work as expected.
* ```Term::isBetaRedex()``` returns whether the term is a beta-redex (λx.t)(s_0,...,s_n).  Since this is an application, the usual checks for applications work to acquire its argument.  The binder x can also be found using ```Term::queryVariable()```.
* To see if a term ```s``` is a meta-application, use ```s.queryHead().isMetaApplication()```. There is no dedicated function to check this since it is so rarely useful. Still, since many of the calls of applications are passed on the application's head, for a meta-application Z⟨t_1,...,t_k⟩(s_1,...,s_n), ```Term::queryMetaVariable()``` returns Z, ```Term::queryNumberMetaArguments()``` returns k, and ```Term::queryMetaArgument(i)``` returns t_i for 1 ≤ i ≤ k (while ```Term::queryNumberArguments()``` returns n and ```Term::queryArgument(i)``` returns s_i).

The restrictions on terms can be verified through simple check functions:
* ```Term::isTrueTerm()``` returns whether the term is a true term. This takes constant time.
* ```Term::isSemiPattern()``` returns whether the term is a semi-pattern. This takes linear time in the size of the term.
* ```Term::isPattern()``` returns whether the term is a pattern. 
* ```Term::isApplicative()``` returns whether the term is applicative.
* ```Term::isFirstOrder()``` returns whether the term is first-order.

All of these take linear time in the size of the term, except for ```Term::isTrueTerm``` which takes linear time in the number of meta-variables.

The restrictions on variables are also checkable as simple properties on a term:
* ```Term::isGround()``` returns whether a term is ground
* ```Term::isClosed()``` returns whether a term is closed
* ```Term::isMonomorphic()``` returns whether a term is monomorphic
* ```Term::isLinear()``` returns whether a term is linear.

The first three take _constant_ time. The linearity check, however, takes O(size of term * log(number of variables)), and causes the allocation of a new structure.

#### Replaceable caching

To query the variables, meta-variables and type variables in a term, use:
* ```Environment<Variable> Term::queryFreeVariables()``` returns the set FV(s)
* ```Environment<MetaVariable> Term::queryMetaVariables()``` returns the set FMV(s)
* ```ReplaceableSet Term::queryFreeReplaceables()``` returns all replaceables (variables and meta-variables) that occur free in a term.
* ```TVarSet Term::queryTypeVars()``` returns the set TVar(s)

It is worth noting that the free replaceables, type variables and also the set of all bound variables are stored internally in each Term. This is why ```Term::queryFreeReplaceables()``` and ```Term::queryTypeVars()``` operate in constant time.  These sets are stored immediately during the construction of each Term.  This is a design decision: the extra space needed to store ReplaceableSets in every Term (and all its subterms) is worth it due to how often we need to look up variables and meta-variables (both during analysis and in the terms package itself).

## 2.3 Alpha-equivalence

TODO

### Well-behavedness

TODO

### In Charlie

TODO

## 2.4 Subterms

TODO
