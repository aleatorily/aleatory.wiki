**Aleatory** is a (for now experimental) library for the random generation 
(and enumeration) of combinatorial objects. It is a *portable* library usable from:
 - Clojure with the JVM runtime, and 
 - Clojurescript with various runtimes (nodejs, browsers...).

## Random sources

You don't generate stuff without a good *random source*. 

The main random source is a Pseudo Random Number Generator (PRNG), in the namespace [aleatory.prng.source](https://github.com/aleatorily/aleatory/blob/master/src/aleatory/prng/source.cljc). 

The only available backend is a portable Mersenne Twister in the namespace [aleatory.prng.mersenne](https://github.com/aleatorily/aleatory/blob/master/src/aleatory/prng/mersenne.cljc), ported from its [origin](http://www.math.sci.hiroshima-u.ac.jp/~m-mat/MT/emt.html) (released under the BSD 3-Clauses licence).
This backend realizes the *good* properties we expect from the random source:
- it is *portable*, the same numbers are generated with the same seed, regardless of the language and runtime
- it is *deterministic*: the same seed yields the same number sequence
- it is *uniform*: each (32 bits, unsigned) number is generated with probability (1/2^32)
- it is *immutable*: only immutable datastructures and pure functions are used (except for the entropic seeding)
- it has *good* statistical properties: in particular the looooooong period.

Other backend PRNGs are considered, especially [Well](http://www.iro.umontreal.ca/~panneton/WELLRNG.html) and [PCG](http://www.pcg-random.org/) but for now MT19937 seems (more than) fine...

**Important**: the library does not require a *cryptographically secure* random generator, so our backend(s) should not be used in such context.

## Generators

A generator takes a description of a class of objects, together with some parameters (e.g. a fixed or fuzzier notion of a size), and uses a random source to generate instances of this class. An alternative is a systematic enumeration of objects of a given class, according to an *enumeration strategy*.

cf. the [generator design doc](https://github.com/aleatorily/aleatory/wiki/Generator-design)
