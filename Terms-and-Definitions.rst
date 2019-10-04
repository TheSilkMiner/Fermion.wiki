In this guide we will refer to certain terms who you should get familiarized to, in order to better understand the
Fermion API. In this page, you'll find a list of all the new terms and their respective definitions in alphabetical
order. Feel free to refer to this page any time you're confused about a term.

Access Transformer
  Also known as AT, an Access Transformer is a type of transformer that makes a given field or method ``public``,
  effectively widening its access to the maximum possible.

API
  Piece of code that does not depend on the underlying implementation and that developers can use to interface with the
  program without having to rely on internals.

ASM
  A library created by ObjectWeb that allows the user to edit the bytecode of classes directly or create new ones from
  scratch using a simple yet powerful API.

Descriptor
  An object that describes either a Class, a Method, or a Field with the necessary terms that are needed for a
  Transformer to run without causing any unintented class-loading. Implementations may also provide additional
  descriptors, which should be constructed with the above data: the API makes no guarantees on new descriptor types.

Fermion API
  API that is part of Fermion. This API is divided into two parts: the Fermion ASM API and the Fermion Runtime API.

Fermion ASM API
  Part of the Fermion API that resides in the package ``net.thesilkminer.mc.fermion.asm.api``. It contains all the
  classes that a client may need to access the Fermion implementation and deal with the loading of Launch Plugin,
  Transformers, and Transformer Configurations.

Fermion Environment
  An environment inside which all Launch Plugins are loaded. It allows for easier sharing of information and checking of
  incompatibilities. It may or may not interact with other environments that are loaded at the same time.

Fermion Runtime API
  Part of the Fermion API that resides in the package ``net.thesilkminer.mc.fermion.api``. It contains all the classes
  and utilities that a client may want to interact with Fermion outside of the Launch Plugin and Transformers area. For
  obvious reasons, this doesn't allow any access to bytecode manipulation libraries.

Launch Plugin
  Part of the mod code that gets loaded by Fermion before the game starts up, and when the Fermion environment is
  created. It is responsible for the creation and registration of the various Transformers that Fermion will then load
  and apply when required. It can be treated almost exactly as a core-mod.

Prefab Collection
  Group of abstract classes that reside in the ``net.thesilkminer.mc.fermion.asm.prefab`` package and that provide some
  skeletal implementations for the API.

Transformer
  Part of a Fermion Launch Plugin that edits the raw bytecode of the specified classes using ASM and the Visitor
  Pattern. It needs to be registered by a Launch Plugin and can be disabled by the user through the configuration.

Transformer Configuration
  Small piece of JSON that is automatically created by Fermion and that contains a brief description of the Transformer
  and a toggle that allows the transformer to be either enabled or disabled by the user. It also wraps the
  Transformer-Specific Configuration, if one is provided.

Transformer-Specific Configuration
  Small piece of JSON that a Transformer may choose to provide or not and that allows the user to configure some aspects
  of the transformation process. If a Transformer chooses not to provide a Configuration, an empty one is automatically
  created by Fermion.

Visitor Pattern
  Pattern used by Fermion and part of ASM. Instead of using an iterative approach, with the entire structure of the
  class already known, the class is visited opcode by opcode, allowing thus an easier injection of custom data without
  having to rely on absolute positioning in the list. This makes the bytecode that gets injected more robust against
  possible class changes (if the implementation is done correctly, of course).
  
.. note::
   If you believe this list is missing some terms or a definition is unclear or incorrect, please contact the developers
   and specify the exact issue.
