Goal
====

Having to specify a ``ClassVisitor``, find the target method and then create a new ``MethodVisitor`` that operates the
needed changes is cumbersome and leads to a lot of boilerplate code. For this reason, the Fermion Prefab Collection
provides two transformers that hide this detail from the client, allowing it to directly transform the target method
without having to write any kind of extra boilerplate.

Data
====

:Author: TheSilkMiner
:Location: ``net.thesilkminer.mc.fermion.asm.prefab.transformer.SingleTargetMethodTransformer``

:Author: TheSilkMiner
:Location: ``net.thesilkminer.mc.fermion.asm.prefab.transformer.TargetMethodTransformer``

How to Use this Prefab
======================

The two Prefabs are similar, yet different. In fact, while ``TargetMethodTransformer`` allows the user to specify an
unlimited amount of methods as targets (that reside in the same class, obviously), ``SingleTargetMethodTransformer``
allows only one. This happens because the instances where a single method needs to be transformed are bigger than the
ones where multiple methods require transformation.

In any case, both transformers require some data to be passed in to the ``super`` call on construction. This data must
be a well formed, populated, and built ``TransformerData`` instance, a ``ClassDescriptor`` that represents the target
class, and one or more ``MethodDescriptor``s that specify which methods should be transformed. Of course, the
``SingleTargetMethodTransformer`` only allows one single ``MethodDescriptor`` to be specified.

In case the client is attempting to create a new transformer based on ``TargetMethodTransformer``, it should override
the ``getMethodVisitorCreators`` method, returning an immutable ``Map`` instance that has the target method descriptors
as keys and visitors as values. More details on how to implement such visitors is provided in the method's Javadoc.

In case the client is attempting to create a new transformer based on ``SingleTargetMethodTransformer``, it should
override the (admittedly simpler) ``getMethodVisitorCreator`` method, returning a ``BiFunction`` as described in the
method's Javadoc.
