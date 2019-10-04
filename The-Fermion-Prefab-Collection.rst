The Fermion Prefab Collection is a set of abstract classes that reside in the ``net.thesilkminer.mc.fermion.asm.prefab``
package.

Goals
=====

The Fermion Prefab Collection has two main goals:

- Allow an easier implementation of some main interfaces such as ``LaunchPlugin`` or ``Transformer``
- Provide some ready-made implementations for some commonly used Transformers, such as method transformers or Runtime
  ATs.

Components
==========

There are various components that are part of the Fermion Prefab Collection at the time of writing. These components
consist mainly of a Basic implementation for both a [[Launch Plugin|Basic-Launch-Plugin]] and a
[[Transformer|Basic-Transformer]] and a set of commonly used transformers. These can be divided into
[[method transformers|Target-Method-Transformers]] and [[Runtime Access Transformers|Runtime-Access-Transformers]] (or
ATs).

Additions
=========

The Fermion Prefab Collection is always evolving and for this reason new classes may be added over time. You can suggest
an addition by contacting the developers, provided it is actually a common use-case.
