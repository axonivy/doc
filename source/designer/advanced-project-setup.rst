.. _designer-advanced-setup:

Advanced Designer Setup
=======================

.. note::
    This chapter is only relevant if you want to use a non-default Designer extension or work with a custom Engine version.
    If you want to work with the newest default version of the Designer and Engine, you can skip this chapter and stick with the instructions provided in the
    :ref:`designer-installation` chapter.

This chapter describes advanced setups for using a specific version of the Engine with your Designer.
The following sections walk you through the most common use cases and explain how to set them up.

As described in the :ref:`Introduction <designer-guide-vscode>`, there are three pieces of software involved when you work with the Designer:

- VS Code -- The IDE
- VS Code Extension -- The Designer
- Axon Ivy Engine -- The Engine

VS Code itself is not controlled by Axon Ivy and has frequent releases. It is therefore paramount that you keep your VS Code up-to-date.

By default, when you install the Designer, you automatically install the newest version of the extension and VS Code will keep the extension up to date for you.
At startup, the Designer will check if there is a newer Engine version available and prompt you to download it before starting.
This ensures that you always have an up-to-date Designer and a matching Engine.


Work with an older Axon Ivy Designer
------------------------------------
You may need to use an older Designer version to replicate a production environment that does not use the latest version.

For example, let's say you want to stay on a specific version, :code:`14.0.3`, even though newer versions have been released.
To stick with version :code:`14.0.3`, you can install a specific version of the Designer.

- Disable the Designer extension auto-update
- Install extension version :code:`14.0.3` via :code:`Install Specific Version...` or by executing the command :code:`Extensions: Install Specific Version of Extension...`

The Designer will automatically download the newest compatible Engine version and use it on startup.

.. warning::
    The Designer might inform you at each startup that a newer Engine version is available.
    Ignore those prompts as long as you work on the older Engine version.


Set a custom Engine version different from the Extensions default
-----------------------------------------------------------------
Apart from installing a specific Designer version and using its default, you can also use a specific Engine version.

To do so, execute the command :code:`Axon Ivy: Configure Engine version`. You can specify either an Engine version in format :code:`<MAJOR>.<MINOR>.<PATCH>` or point to a directory where you have a locally running engine. The command will inform you if your desired engine version you type in is not compatible with the installed Designer version.
