.. attention::
   Make sure to read and understand fully the [[guidelines and conventions|API-Guidelines-and-Conventions]] before
   attempting to create your own Launch Plugin.

.. note::
   In this guide, we will refer to some Fermion-Environment-specific terms. In case you're confused or don't know the
   meaning of some or all of these terms, please refer to the [[Terms and Definitions|Terms-and-Definitions]] page in
   this wiki.

Creating a Skeletal Launch Plugin
=================================

A Launch Plugin in Fermion implements the ``LaunchPlugin`` interface, either directly or indirectly. While you can do
that manually, in this guide you are going to use Fermion Prefab Collection, which provides an easier and quicker
implementation.

First off, you should create a new package where all your Launch Plugin classes will reside. In it, create a new class
that extends from ``AbstractLaunchPlugin``.

The ``super`` call requires an ID, which will be your unique plugin ID. Refer to the
[[conventions|API-Guidelines-and-Conventions]] for more information on how to construct such an ID.

Now, override the ``populateMetadata`` method and use that to set the various details of your Launch Plugin. A name,
a version, and a description are required details. Refer to the Javadoc for more information on how the details should
be populated.

Last, but not least, implement the ``getRootPackages`` method and give it the root package of the Launch Plugin you
have just created.

Telling Fermion Where your Launch Plugin Is
===========================================

Congratulations, you've successfully created your first Launch Plugin. If you try to run the game now, it will not be
loaded nor recognized by Fermion. You won't see it in the mod list exactly for this reason. Your next job is tell
Fermion that your mod has a Launch Plugin that should be loaded, at least if all its parameters are correct.

To find Launch Plugins, Fermion relies of what is called a ``ServiceLocator``, also known as the service pattern. This
API is provided natively by Java and allows a loader to lookup API implementations without knowing them before-hand. A
detailed explanation of this system is out of scope for this guide: you only need to know **how** to add your Launch
Plugin to the list.

Create a new directory called ``services`` inside ``META-INF``. In it you should place a text file that points to the
class that represents the entry point of the Fermion API: ``net.thesilkminer.mc.fermion.asm.api.LaunchPlugin``. The file
**must** be called exactly like that and it cannot have any extensions.

Open the file you've just created. In it you should write the fully-qualified name of your ``LaunchPlugin``
implementation on the first line and then add a new line to the end of the file. As an example, refer to the following
snippet, where all new lines have been highlighted with the ``\n`` characters::
    
    com.example.mod.asm.ExampleModLaunchPlugin\n
    \n

The above snippet assumes that your Launch Plugin is an instance of the class
``com.example.mod.asm.ExampleModLaunchPlugin``.

Test Run
========

Great! Now Fermion knows how to load your Launch Plugin: it's time to launch the testing environment. Launch the client
configuration and let it load until the end. Open up the Mod List: you should see near the top a mod entry with the
same name as the one you gave to the metadata builder in ``populateMetadata``.

If so, that's great! You are set and now you can [[create your own Transformer|Creating-a-Transformer]].

Troubleshooting
===============

Creating a Launch Plugin is a straight-forward process, but it may still prove to be a problem for people that are new
to the API. For this reason, here is a common list of what you can do if your Launch Plugin fails to load. Feel free to
contact the developer team on Discord (or any other media but GitHub Issues) in case of questions.

- If the testing environment crashes before the window is displayed (i.e., the window never appears), Fermion has
  errored when loading either your plugin (most probably) or itself. You should check the logs and see whatever type of
  error message is printed out in the console: most of the times it'll point you to exactly the specifics of what is
  missing or done incorrectly in your own Launch Plugin. If the error appears to come from Fermion itself (**not** from
  the API), feel free to report an issue.
- If the testing environment loads successfully but your Launch Plugin isn't displayed in the Mod List, it means that
  Fermion failed to find your Launch Plugin. Ensure that the file inside the ``services`` directory exists and is
  formally correct.
