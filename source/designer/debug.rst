.. _debug:

Debugging
=========

This chapter explains how to debug your Axon Ivy processes.
There are two things you can debug

1. The Axon Ivy process itself. Inspect your process elements when simulating to understand the process.
2. The Axon Ivy engine and the Java classes that are executed during your process. This means your own Java files as well as stepping into the engine code.


.. _debug-process:

Process Debug
-------------
- In your open process, :ref:`add a breakpoint <process-editor-quick-actions-toggle-breakpoint>` on a process element
- There should pop up a notification in the bottom-left corner, telling you that you have no running debug session. Press :code:`Start Process Debug` to start a session.
- If no notification appears, start a debug session with the command :code:`Axon Ivy: Attach Process Debugger`
- After starting the session, the :ref:`designer-views-run-and-debug-view` should indicate that you have a new debug session running. You should also see the debug toolbar.
- Start your process simulation. The simulation should stop at the breakpoint and you can inspect the variables in the :ref:`designer-views-run-and-debug-view`.

.. figure:: /_images/vscode/debug-view.png


.. _debug-java:

Java Debug
----------
- Activate the :ref:`designer-settings-run-engine-debug` setting
- Restart the extension, so that the setting can take effect by running :code:`Developer: Reload Window`
- Then start the Java debugger by running :code:`Axon Ivy: Attach Java Debugger`
- Set a breakpoint somewhere in a Java file as described here `Setting a breakpoint <https://code.visualstudio.com/docs/debugtest/debugging#_breakpoints>`_

Starting your process simulation should now stop at the breakpoint and let you inspect your Java classes.
