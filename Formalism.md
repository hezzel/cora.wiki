# Types

## Definition

The type system in Charlie considers _polymorphic data types_.  This is defined as follows.  We assume given a set SORTS of _sort constructors_, each with an arity: an integer ≥ 0.  We also assume given a possibly infinite set of _type variables_ TYPEVARS.  Then the set TYPES of all types is inductively defined as follows:

* every element of TYPEVARS is a type
* if c ∈ S has arity n, and σ1,...,σn are all types, then c(σ1,...,σn) is a type (such a type is called a _sort_, and also called a _base type_ if n = 0, or a _data type_ if n > 0)
* if σ and τ are types, then σ → τ is a type (such a type is called an _arrow type)

We say that a type is:

* _simple_ if it is built exclusively from base types and the arrow constructor (i.e., no type variables or sort constructors with arity > 0) are used in its construction)
* _monomorphic_ if it is built without type variables

## Notation

We usually omit the brackets on a base type (i.e., we just write c instead of c()).

The type arrow is right-associative, so σ → τ → ρ should be read as σ → (τ → ρ).  Note that all types can be written as σ1 → ... → σn → τ where τ is either a sort or a type variable (and n ≥ 0).

## Theory types

We additionally assume given a set S{theory} ⊆ SORTS of sort constructors with arity 0.

Then, a _theory sort_ is one of the base types c ∈ S{theory}.
A _theory type_ is a type built only from base types and arrows.
Note that theory types are by definition simple.

## Type substitutions

A _type substitution_ is a partial function from TYPEVARS to TYPES.  A type substitution subst is applied to a type by replacing each occurrence of a variable in its domain, by the corresponding value.

So for example, for a type σ = c($a, $b) → $a, with $a and $b type variables, and a subtitution subst = [$a := Int, $c := List -> Bool], applying subst to σ yields c(Int, $b) → Int.  We say that this new type is an _instance_ of σ.

## In Charlie

Types are defined in charlie.types.

The following classes are the most relevant:

* The class charlie.types.Type represents types.
* Types can be constructed using charlie.types.TypeFactory.
* Types can be printed using charlie.types.TypePrinter or any class inheriting it. (The built-in toString() function is meant for debugging and unit testing, and should typically not be used when printing to users, if only because you cannot be sure their output style supports the inherent unicode.)

We recommend reading the comments in both Type and TypeFactory.
All types are immutable, so can be copied around as needed.

Some notes:

Sort constructors are defined by their (String) name. So, in theory they are not restrained by the set SORTS, and there can be infinitely many; moreover, sort constructors do not carry an arity. Instead, it is the responsibility of the classes creating or using types to ensure that sort constructors are used consistently. This is for instance done in the TRS module.

Type variables are also defined by their (String) name, and are always printed with $ in front of their name. Within the Cora parser and output, the $ is what distinguishes type variables from base types, so in principle base types that start with a $ should never be created (although it is permitted for instance for the sake of error handling).

The Type class is _sealed_ and all its instances are records, so you can do pattern matching on types using switch.

There are currently three theory sorts: Int, Bool and String. All of these can be created through the TypeFactory. It is possible that additional theory sorts -- or support for user-defined theory sorts -- will be added in the future.

## Restricted applications

In many cases, programmers may wish to write tools for limitations of the formalism.  Particular cases are:

### Unsorted term rewriting systems

In this case, there is only one sort: the base type "o".
The only types that are considered are o itself, and arrow types of the form o → ... → o → o.

Most relevant functions are:

* Base osort = TypeFactory.defaultSort;
* Type arrowtype = TypeFactory.createDefaultArrow(int n); // creates o → ... → o → o with n arrows, so in total n+1 os
* type.queryArity() // returns the number of arrows in the given type

### Many-sorted term rewriting systems.

In this case, the only sorts are base types, and the only types that are considered are of the form base1 → ... → basen → base, with n ≥ 0.

Most relevant functions are:

* Base mysort = TypeFactory.createSort(String name);
* Type arrowtype = TypeFactory.createSortDeclaration(List<Base> inputs, Base output)
* type.queryArity() // returns n if type = base1 → ... → basen → base
* maybe: type.querySubtype(1) returns base1 if type = base1 → ... → basen → base, and type.querySubtype(2) returns base2 → ... → basen → base
