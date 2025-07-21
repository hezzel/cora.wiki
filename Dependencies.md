An important goal for Cora is to be easily maintainable. As part of this, we try to limit third-party dependencies as much as possible. Hence, we use the following policy:

* Avoid using third-party tools or libraries unless they really add something.
* If a third-party tool or library is used, its usage should be limited to a single file, which can easily be replaced by a file that does not have the dependency.

For example, we might want to use a class that calls an API to for instance interact with Z3 in an optimal way (rather than the usual SMT solver approach of passing information through files and parameters). This is fine, so long as
1. this class implements the SmtSolver interface
2. everything else in the program only interact with the interface, except perhaps one place (say, App.java or Parameters.java) where the class is created
Then, if Z3 is not available on some system (or its API changes too much), all we would need to do is remove the file, and change the one place to put a different SMT solver in.

Another example is that we may want to use a sophisticated mathematics library for a range of functionalities, not necessarily limited to one class. These abilities might not be feasible to replicate without that library. If that is so, the library should be hidden inside a facade: create an interface for the functionalities that you want from the library, but which may return a failure option if the functionality is simply not available, and write an alternative implementer that does not use the library (and probably fails a lot). Again, it should only be a single change to swap from the real class to the replacement.

Note that this policy for instance means that it would be a bad idea to use the guava "immutable" classes.  Instead, there are three classes in charlie.util, representing immutable lists, sets and maps (with maps only taking strings as keys).
