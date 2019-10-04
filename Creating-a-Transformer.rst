.. attention::
   Make sure to read and understand fully the [[guidelines and conventions|API-Guidelines-and-Conventions]] before
   attempting to create your own Launch Plugin.

.. note::
   In this guide, we will refer to some Fermion-Environment-specific terms. In case you're confused or don't know the
   meaning of some or all of these terms, please refer to the [[Terms and Definitions|Terms-and-Definitions]] page in
   this wiki.

A Note on Transformers
======================

Creating a Transformer is completely up to you now: it entirely depends on what you want to transform, how and for which
reason. Nevertheless, this page has been created to guide you on the registration of the Transformer and providing some
quick Troubleshooting steps.

Also, note that some commmon transformer uses have already been covered in the Fermion Prefab Collection: you are
invited to check whether a specific use case has already been covered. For any suggestions, feel free to contact the
developers through Discord or open a Feature Request on GitHub. Note that the Fermion Prefab Collection has been kept as
generic as possible for a reason.

Creating a Transformer
======================

A Transformer can be created by implementing the ``Transformer`` interface. You can either do this directly or
indirectly. You are also free to extend one of the implementations that are provided by the Fermion Prefab Collection.

In any case, refer to the Javadoc that describes in the detail how the class should be implemented. On a standard note,
all Transformers require a ``TransformerData`` that contains the owning Launch Plugin, the name, and a brief description
to be considered well-formed. A ``TransformerConfiguration`` instance is also required, but it may be empty.

.. note::
   In the rest of this guide we are going to use ``com.example.mod.asm.ExampleTransformer`` as the Transformer
   implementation class.

Registering the Transformer
===========================

Once a Transformer has been created, it must be registered to the given ``TransformerRegistry``. If you've followed the
previous guide on [[how to create a Launch Plugin|Creating-a-Launch-Plugin]], then the registration process is greatly
simplified.

Inside your Launch Plugin constructor, call the ``registerTransformer`` method, passing it a new instance of the
Transformer you want to register. The Launch Plugin will then handle the registration automatically at the right moment
in its lifecycle. E.g.::

    public ExampleModLaunchPlugin() {
        super("examplemod.asm");
        this.registerTransformer(new ExampleTransformer(this));
    }

.. attention::
   If you haven't followed the guide mentioned previously, you may have implemented the ``LaunchPlugin`` interface
   directly. In this case, the registration process is handled through a ``Consumer`` that is supplied to the Fermion
   implementation through the ``getTransformerRegister`` method.

Test Run
========

You can now run the testing environment and check if your Transformer was loaded or not. Launch the client configuration
and wait for it to load completely. Open up the Mod List and find your Launch Plugin entry. In its description you will
be able to see a list of the Transformers that are currently registered, divided into the disabled and enabled
categories.

If you are able to find the Transformer you created, that's great! You have successfully mastered the basics of the
Fermion API.

Troubleshooting
===============

Creating a Transformer and then registering it is a straight-forward process, but it may still prove to be a problem for
people that are new to the Fermion API. For this reason, this is a list of common problems you may encounter and ways to
fix them. Feel free to contact the developer team on Discord (or any other media but GitHub issues) in case of
questions.

- If your Transformer isn't shown in the description of the Launch Plugin, then it either means that you've disabled
  something you shouldn't have in the Fermion configuration (highly unlikely) or that you didn't register the
  Transformer correctly (more probable). You should check your Launch Plugin implementation for missing registration
  calls. Your IDE may also warn you about unused classes.
- If your Transformer isn't enabled when it should be or vice versa, check the configuration for your own Launch Plugin.
  It is located at ``config/FermionEnv/yourlaunchpluginid/transformers.json``.
