The Fermion Companion is the Launch Plugin bit of Fermion: it gets automatically loaded and is responsible for some of
the transformations that are required for Fermion to do its work.

At the same time, it is also a great source of examples and tests: it provides an implementation example for every kind
of Transformer of the Fermion Prefab Collection and also for some of the more advanced features that are provided by
the API (e.g. [[name remapping|Method-and-Field-Name-Mapping]] or [[configurations|Configurable-Transformers]]).

The Fermion Companion is included by default in every Fermion Environment and gets loaded at the same time as other
Launch Plugins, while having more access to the internals of Fermion itself.

In any case, it is implemented completely as a Launch Plugin, so it can be used as an example of how a Fermion Launch
Plugin should be created, according to best practices and this guide itself.

To inspect the code, please browse the ``net.thesilkminer.mc.fermion.companion`` package.
