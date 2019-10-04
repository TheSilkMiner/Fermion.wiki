Setting up Gradle
=================

Maven Setup
-----------
At the moment of writing this wiki, there is not an available Maven from where you're able to fetch the dependency
automatically, so a Maven-friendly setup is not possible. Refer to `Local file Setup`_ instead.

Local file Setup
----------------
Download the latest version of Fermion for whatever Minecraft version you want to develop for. E.g., the latest version
of Fermion that is compatible with Minecraft 1.14.4, if you want to develop for that version.

After you've downloaded the file, place it in a directory called ``libs`` in the root of your project.

Now open your ``build.gradle`` file, find the ``repositories`` block and add the ``libs`` directory as a flat directory
repository. You can do that with the following snippet of code::
    
    repositories {
        flatDir {
            dirs 'libs'
        }
    }

.. attention::
   This snippet belongs outside of the ``buildscript`` directive in Gradle. That section influences the ``buildscript``,
   not the dependencies of your project. For this reason, you should **not** edit anything inside the ``buildscript``
   directive unless you know what you're doing.

Now you're free to specify the file you've downloaded as a dependency of your project. To do this, you need to find the
``dependencies`` block inside your ``build.gradle`` file and add the dependency as given in the following snippet::
    
    dependencies {
        /* Minecraft dependency is here, do not touch it */
        
        compile fg.deobf(name: 'YourFileNameWithoutJarHere')
    }

``YourFileNameWithoutJarHere`` should be replaced with the name of the JAR you've downloaded without the extension.
E.g., if the file you've downloaded is called ``Fermion-1.0.0.jar``, then you should use ``name: 'Fermion-1.0.0'`` in
your snippet. Also, the usage of ``fg.deobf`` is optional, since Fermion doesn't get reobfuscated during the build
process.

.. note::
   Note that this snippet is only valid when using ForgeGradle version 3 and above. If you're depending on other, older
   ForgeGradle versions, the syntax may differ.

Checking the Results
====================

Once you've refreshed the project in your IDE of choice, Fermion should be correctly imported and you should be able to
refer to classes that are present in the Fermion JAR.

To ensure that the Fermion environment is correctly set-up, you should run the client testing environment through your
IDE and open up the Mod List. You should see three Mods that refer to Fermion. If you see three entires, then the setup
process has completed successfully. Otherwise, please check if you've completed all the above steps.

Attaching the Sources
=====================

It is highly suggested that you attach the sources for the JAR you're using, so that you can not only inspect the
default implementation, but also refer to the Javadoc if and when needed.

The Sources jar can be downloaded from the corresponding release on GitHub, the Maven repository and/or any other
places where Fermion is legally distributed.

The attaching part depends on the IDE and your environment, so there isn't a one-for-all guide. You should look up any
information you may need on how to do this in your IDE.

Examples of a Working ``build.gradle``
======================================

For examples of a working ``build.gradle``, you can refer to the
[[list of Launch Plugins implemenations|Known-Launch-Plugins]] page.

What Happens Next
=================

Your mod now depends on Fermion, but it still doesn't leverage any of its functionalities. To continue, refer to the
[[Creating a Launch Plugin|Creating-a-Launch-Plugin]] page.
