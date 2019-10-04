Every Fermion Launch Plugin runs inside the Fermion Environment, which is shared by all the other Launch Plugins that
are loaded in that same session. It is thus possible for a Launch Plugin to read from and write data to the Fermion
Environment. At the same time, it is also possible for a Launch Plugin to identify an incompatibility in the current
session.

Querying the Environment Properties
===================================

A Launch Plugin can query the Environment only in two places: the ``validateEnvironment`` and the
``onPostTransformersRegistration`` methods. In both of these cases, it is possible for a Launch Plugin to query the
state of the current Fermion Environment by using one of the provided methods.

A Launch Plugin can either obtain the current value of a property with the given key, if it is present, or compute a
new one if it isn't. It can also check the list of the currently loaded Launch Plugins and obtain their instances.

Validating the Environment
==========================

The validation can only be performed during the ``validateEnvironment`` method call and it must either return normally
or throw an exception. If the environment is valid, then the Launch Plugin should return normally from the method, else
it should throw an instance of ``IncompatibleEnvironmentException``.

Note that throwing an exception should only be done in really exceptional circumstances and normal Launch Plugins should
never have to worry about the environment other than checking for properties or computing them.

In any case, it is necessary for the thrown exception (if it is thrown) to specify the actual cause of the
incompatibility and note a possible resolution if it is known by the Launch Plugin.
