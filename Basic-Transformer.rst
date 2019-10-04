Goal
====

The goal of this basic implementation is to provide an easier layer for Transformers implementations when they need to
actually implement the ``Transformer`` interface. While the interface itself doesn't require that much work to implement
correctly, some properties may need some repetitive containers that are unneded at the start. One such example is the
``getClassesToTransform`` method, that requires a non-empty set to be constructed.

Additionally, non-configurable transformers would have to implement the ``provideConfiguration`` method every single
time with an empty-like implementation, and this may not be desirable.

Data
====

:Author: TheSilkMiner
:Location: ``net.thesilkminer.mc.fermion.asm.prefab.AbstractTransformer``

How to Use this Prefab
======================

Extend the class and provide to its ``super`` constructor a fully built instance of ``TransformerData`` and specify a
list of ``ClassDescriptor``.

The ``TransformerData`` instance should be complete with the owning plugin ID, a name for the transformer, and a
description. The list of ``ClassDescriptor`` given must be at least one and represent the targets of this class
transformer.

.. attention::
   While it is entirely possible for a transformer to specify more than one target, it is suggested to avoid for
   simplicity and portability.

You should then implement the ``getClassVisitorCreator`` method as described in the Javadoc and matching your intentions
for this transformer.
