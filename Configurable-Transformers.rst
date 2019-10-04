Introduction
============

As an attempt to make transformers more flexible for the end users, Fermion has the possibility of defining Configurable
Transformers. These transformers expose what is called a Transformer-Specific Configuration, in the form of a parseable
JSON object.

While Configurable Transformers are a pretty niche feature, the Fermion API has first class support for their
implementation.

What Should be Exposed
======================

The configuration options that should be exposed are completely up to the creator of the Transformer. They can range
from variables that should be injected to literally different injection methods or hooks (e.g., using an invasive method
that is better suited for small modpacks whereas attempting to use a more compatible approach with more mods).

A Transformer-Specific Configuration has no restrictions on the types that can be exposed to the end user: it is the
Transformer's responsibility to deal with the conversion from and to JSON.

How to Implement
================

The Fermion API provides a ``TransformerConfiguration`` class that has the job of handling the serialization and
deserialization of the different configuration values.

.. attention::
   The name of the class is unfortunately a little bit misleading. As already stated, ``TransformerConfiguration`` does
   **not** store any configuration data. Rather, it acts as a mere container for the serializing and deserializing
   functions that deal with the Transformer-Specific Configuration.

Each ``TransformerConfiguration`` object requires a serializer, a default configuration provider, and a deserializer.

The serializer is called only when no configuration is available and should load create a new JSON object that contains
all the necessary configuration properties.

The default provider is instead called every time a Configuration is loaded. It should provide a JSON object with either
all the values that weren't initially present populated with default values or the ones specified by the user. It is
allowed for non-changeable elements (such as comments) to be overridden when attempting to validate a JSON
configuration.

The deserializer should instead handle the reading of the configuration and load the necessary data into the Transformer
internals.

Examples
========

The Fermion Companion Launch Plugin implements a configurable transformer in the ``vanity`` subpackage. While that code
is not the most efficient and cleanest one to handle Transformer-Specific Configurations, it is perfectly valid to use
as a reference and subsequent starting point.
