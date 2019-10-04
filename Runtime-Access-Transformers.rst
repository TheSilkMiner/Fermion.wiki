Goal
====

The presence of Access Transformers has a long history in the modding environment, and Fermion is no exception. Rather
than applying them at development time, though, Fermion decided to apply them at runtime, to match exactly what happens
in production.

The goal of these transformers are thus to provide an easier and strongly-typed way to define Access Transformers that
apply both in development and in production. For this reason they also have some particular descriptors and APIs that
should be known and used correctly.

Data
====

:Author: TheSilkMiner
:Location: ``net.thesilkminer.mc.fermion.asm.prefab.transformer.RuntimeFieldAccessTransformer``

:Author: TheSilkMiner
:Location: ``net.thesilkminer.mc.fermion.asm.prefab.transformer.RuntimeMethodAccessTransformer``

How to Use this Prefab
======================

Differently from other Prefabs that are hosted in the Fermion Prefab Collection, you won't need to override any
methods to create an instance of this transformer: in this case the entirety of the configuration is done through the
constructor ``super`` invocation.

.. note::
   People may notice that this class is still abstract even if it could be moved to non-abstract. The reason for this is
   internal policies.

Both the Runtime Field AT and the Runtime Method AT follow the same structure regarding the ``super`` calls: they both
need a fully populated and built ``TransformerData`` instance and at least one ``TargetDescriptor``.

``TargetDescriptor``s are specific for each of the two types of Runtime ATs. Even if they are different, they share a
similar structure. In fact, every ``TargetDescriptor`` requires the client of this Prefab to specify the target (be it
a field or a method) and an Accessor Method. For more information on what an Accessor Method, refer to the specific
transformer Javadoc.
