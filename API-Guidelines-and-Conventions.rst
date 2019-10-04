Reason of these Guidelines and Conventions
==========================================

Fermion relies a lot on well-formedness of its Launch Plugins and Transformers. Due to the very down-to-the-core nature
of this library, the implementation poses some restrictions on how the various methods of the API should be used. These
guidelines thus exist to ensure that clients of the API can expect consistent behavior on all the possible
implementations.

In addition to this, Fermion has some defined conventions that will help you and your users to find their way in the
Fermion API.

API Guidelines
==============

- You must place the Fermion Launch Plugin and all its related classes in a separate package or subpackage inside your
  mod.
- The Launch Plugin and the mod part should not interact with each other, nor depend on one another.
- You cannot directly reference classes (i.e. ``SomeClass.class`` or ``Class.forName("SomeClass")``) in your Launch
  Plugin unless they are part of the Java Standard Library (e.g. ``java.util.List``), they refer to primitive types
  (i.e. ``int.class`` and related), they are part of the Fermion API, or they are part of your Launch Plugin.
- You can only refer to classes that are part of the Fermion API, as described in the
  [[definitions page|Terms-and-Definitions]].
- You may refer to classes that are part of the Fermion Prefab Collection, as described in the
  [[definitions page|Terms-and-Definitions]].
- You cannot use any part of ObjectWeb's Node API. You can only refer to the Visitor API.
- You must not operate directly on the given visitors: you should rather create new visitors that do what they are
  supposed to do through overriding of methods.
- You must always refer to the Javadocs and read them completely before attempting to use the class or method. This way
  you may discover some implementation details that you have to take note of.

API Conventions
===============

- You should place your Launch Plugin in a subpackage of your mod. That subpackage should be named ``asm``. E.g., if
  your mod's package is ``com.example.mod``, your Launch Plugin should reside completely in ``com.example.mod.asm``.
- You should name your Launch Plugin with the same mod ID of your main mod and add a ``.asm`` at the end. E.g., if your
  mod's mod ID is ``examplemod``, your Launch Plugin ID should be ``examplemod.asm``
- You should use only lowercase and underscore (``_``) separated names for both the Launch Plugin ID and the
  transformers name (except as described in the previous point).
- You should make all transformers disabled by default unless their effect is needed for the correct working of your
  Launch Plugin and mod (e.g., purely cosmetical transformers should be disabled by default).
- The version of your Launch Plugin should match the version of your mod.
- Every "transferring attempt" between mod and Launch Plugin is heavily forbidden. If you need to do that, you should
  implement an information retrieval method in your visitors. Refer to the Fermion Companion's ModList transformer for
  an example.
