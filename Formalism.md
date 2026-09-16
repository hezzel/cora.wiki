# Types

## Definition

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

## Notation

We usually omit the brackets on a base type (i.e., we just write c instead of c()).

The type arrow is right-associative, so σ → τ → ρ should be read as σ → (τ → ρ).  Note that all types can be written as σ1 → ... → σn → τ where τ is either a sort or a type variable (and n ≥ 0). We call n the _arity_ of this type.

### In Charlie

If type is σ1 → ... → σn → τ with τ not an arrow type, then

* ```type.queryArity()``` returns n
* ```type.queryOutputType()``` returns τ

Types can be printed using charlie.types.TypePrinter or any class inheriting it; by default, the above notation will be used, but it is possible to write classes inheriting TypePrinter that deviate from this.

### Printing types in Charlie

_Warning:_ the default Type::toString() function is meant for debugging and unit testing, and should not be used when printing to users! Users may use a variety of output styles (e.g. a bash window or html output), and each of these ways may require a different style of printing; in particular the way the arrow should be printed can vary greatly (e.g., whether we should use Unicode, an arrow "->" or something that does _not_ contain > for use in HTML output).

Instead, outputting a type to the user should be done using an instance of TypePrinter; at the start of the program you can then choose an appropriate TypePrinter based on user preferences.  If you are using an instance of charlie.printer.Printer, it is set up directly with a suitable TypePrinter for the style of printing you are using.

If the default toString() functionality is problematic, you can change the default TypePrinter that is used to generate it, by setting TypePrinter.DEBUGPRINTER to some other instance of TypePrinter at the start of program execution or a unit test. In the case of unit tests, do set it back afterwards, though, since a lot of unit tests assume the default implementating, so changing the DEBUGPRINTER will cause a lot of tests to fail.

## Type order

The _order_ of a type is recursively defined as follows:

* order(ι) = 0 for ι a base type
* order(c(σ1,...,σn)) = max(order(σ1),...,order(σn))
* order(σ → τ) = max(order(σ)+1, order(τ))
* order($α) = ∞ for $α a type variable

### In Charlie

The type order of a type can be queried using ```Type::queryTypeOrder()```.  However, instead of infinity this method returns INTEGER.MAX_VALUE for any non-monomorphic type.

## Type substitutions

A _type substitution_ is a partial function from TYPEVARS to TYPES.  A type substitution subst is applied to a type by replacing each occurrence of a variable in its domain, by the corresponding value.

So for example, for a type σ = c($a, $b) → $a, with $a and $b type variables, and a substitution subst = [$a := Int, $c := List -> Bool], applying subst to σ yields c(Int, $b) → Int.  We say that this new type is an _instance_ of σ.

### In Charlie

To find the type variables that occur in a given type, use ```type.getTypeVariables()``` .  Alternatively, to add them to an existing (mutable) Set<TVar>, use: ```type.storeTypeVariables(set)```

Type substitutions are _not_ implemented in the types package: instead, there are two interfaces:
* ```Type.ISubstitution { public Type get(TVar alpha); }``` Here, the ```get``` method should return a type for variables in the domain, and null for variables not in the domain.  This can easily be implemented by a simple wrapper around a Map<TVar,Type>, or you could use ```charlie.substitution.MutableSubstitution``` (or ```charlie.substitution.Substitution.of(...)```)
* ```Type.MSubstitution extends ISubstitution { public boolean extend(TVar key, Type v); }```  This is an extension of ```ISubstitution``` that allows the substitution to be extended by adding type variables to its domain that were not previously in it.  The method ```extend```, when given a key that is not yet in its domain, should extend the substitution to include the mapping ```key:=v``` and return true.  It is not relevant what happens when ```extend``` is called with a key that _is_ already in the domain, since this will never happen.

To apply a type substitution to a type, use: ```type.substitute(ISubstitution subst)``` . To find out if there is a type substitution subst so that applying subst to typea would yield typeb, use: ```typea.match(typeb, MSubstitution subst)``` .

## Final implementation notes regarding types

Sort constructors are defined by their (String) name. So, in theory they are not restrained by the set SORTS, and there can be infinitely many; moreover, sort constructors do not carry an arity so it is possible to create both c(a) and c(a,b) (for instance). Instead, it is the responsibility of the classes creating or using types to ensure that sort constructors are used consistently. This is for instance done in the TRS module.

Type variables are also defined by their (String) name, and are always printed with $ in front of their name. Within the Cora parser and output, the $ is what distinguishes type variables from base types, so in principle base types that start with a $ should never be created (although it is permitted for instance for the sake of error handling).

# Terms

## Definition

To define _terms_, we assume given the following disjoint sets:
* SYMBOLS of function symbol names (notation: f in SYMBOLS)
* BINDERS of binders, each binder equipped with a type (notation: x :: type in BINDERS)
* METAVARS of meta-variables, each meta-variable equipped both with a type, and an arity with 0 ≤ arity ≤ arity(type) (notation: x :: (n, σ1 → ... → σn → τ) in METAVARS)

The set of polymorphic terms is now defined as the set of all expressions s such that s :: σ can be derived for some σ in TYPES 
* if f ∈ SYMBOLS and σ ∈ TYPES, then f_σ :: σ (f_σ is a _function symbol_)
* if x :: σ ∈ BINDER, then x :: σ (x is a _binder_)
* if s :: σ → τ and t :: σ then s(t) :: τ (s(t) is an _application_)
* if x :: σ ∈ BINDERS and s :: τ then λx.s :: σ → τ (λx.s is an _abstraction_)
* if Z :: (n, σ_1 → ... → σ_n → τ) ∈ METAVARS and s_i :: σ_i for 1 ≤ i ≤ n, then Z[s_1,...,s_n] :: τ (Z[s_1,...,s_n] is a _meta-application_)

### Variables

We define the set VARIABLES := BINDERS ∪ { x :: type | x :: (0,type) in METAVARS }, and say that a term is a _variable_ if it is either a binder, or a meta-application Z[s_1,...,s_n] with n = 0.  If n = 0 we will typically indicate this variables just as Z rather than Z[].

We call meta-variables Z either _non-binder variables_ (if Z has arity 0) or _higher meta-variables_ (if Z has arity > 0).

Binders and meta-variables serve different purposes, with binders used in abstractions, and meta-variables used for matching. In many forms of term rewriting, higher meta-variables are not considered, so in those cases we only have variables.