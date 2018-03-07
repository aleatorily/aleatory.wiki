In this document, we discuss the `aleatory` generators from a design perspective.
The actual implementation may or may not follow the ideas discussed here.

The main design choice of the library is to identify the notion of a (combinatorial) class of objects to that of a generator for this class. The intent is to have a *declarative* way of building a generator.

## Atomic vs. Compound

We distinguish two broad categories of generators:
- the **atomic** generators, vs.
- the **compound** generators

An atomic generator describes a class of "simple" objects without an internal structure (or at least not a complex ones). This covers the basic data-types such as booleans, numbers, strings, etc. An atomic generation is (structurally) of size 1, hence the name.

The class targeted by a compound generator has, on the contrary, a notion of an internal structure and related size. A good example is a tree structure with size the number of its internal nodes. A tree generator is one of the most important kind of compound generators. Other compound generators are e.g. sets, multisets, maps (in the Clojure way), etc.

