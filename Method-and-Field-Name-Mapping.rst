The Reason
==========

A Fermion Launch Plugin usually gets built to run both in a development environment and in production. There may be some
differences in these two environments regarding the game structure (such as method name changes, with MCP names used in
development and SRG in production). For this reason, Fermion provides a way for Transformers to always be sure to target
the correct method both in production and in development.

How to Remap Method and Field Names
===================================

It is possible to remap field and method names through the ``MappingUtilities`` API class, by calling the respective
method according to which domain the name is part of. The mapping direction depends on the implementation (generally,
it can be defined as ``SRG -> MCP``).

.. attention::
   Note that the remapping tables get loaded later on in the lifecycle, after the initialization of all the Launch
   Plugins. For this reason, it is not only wrong to rely on the output of the ``MappingUtilities`` API when
   constructing Transformers or Launch Plugins, but it may also cause errors. You should call this API **only** during
   the transformation phase (i.e., in the visitors that your Transformers provide).

Interactions with the Prefab Collection
=======================================

The Transformers of the Prefab Collection that require either a method or a field descriptor to be provided in
construction phase will automatically remap the name given at runtime, if needed. Note that this will not modify the
passed in descriptor.
