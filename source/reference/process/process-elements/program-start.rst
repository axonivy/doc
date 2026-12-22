.. _process-element-program-start:

Program Start
=============

|element| The *Program Start* element is located in the *Event & Gateway*
drawer of the process editor palette.

Element Details
---------------

The Program Start element allows you to start a process by a custom trigger.
Therefore, it is perfect to integrate legacy-systems or any java-implementation
you can think of being useful in starting workflow-cases. 

VS Code Designer
----------------

In the VS Code Designer, Program Starts are disabled by default. This prevents
them from firing start signals during development and interrupting the
developer.
To activate a Program Start, select the element in the process editor and click the "Activate Program Start" button.
The Program Start is activated and will fire as soon as its custom trigger fires.
It will remain active until the application is restarted.


Inscription
-----------

.. include:: _tab-name.rst


Java Bean Tab
~~~~~~~~~~~~~

On this tab you define the Java class to be executed.

.. figure:: /_images/process-inscription/program-start-tab-start.png
   :alt: Start tab

   Start tab

Java Class
   Fully qualified name of the Java class that implements the
   ``ch.ivyteam.ivy.process.eventstart.IProcessStartEventBean`` interface.

Permission
   Defines the role that is required to be able to start a process. The
   bean will set up an authorized session that calls the
   ``fireProcessStartEventRequest()`` from the ``eventRuntime`` to
   trigger a process.


Configuration Tab
~~~~~~~~~~~~~~~~~

The custom editor UI provided by the implementation of 
:code:`ch.ivyteam.ivy.process.program.ui.ProgramEditorUi`
allows to configure its execution.

.. figure:: /_images/process-inscription/program-start-tab-configuration.png
   :alt: Configuration Tab

   A custom editor example


.. _process-element-program-start-existing-beans:

Existing Beans
--------------

TimerBean
  A bean that starts processes periodically with a defined delay or at certain
  times defined by a daily time or standard CRON expression. The configuration can either
  be configured directly or indirectly via a variable. If the variable changes
  the bean is reconfigured automatically.


Implementation
---------------

.. include:: _programMaven.rst

API reference
~~~~~~~~~~~~~~~~~~~~

The Program Start consumes a Java class that implements the
:code:`ch.ivyteam.ivy.process.eventstart.IProcessStartEventBean`
interface. 

The common way to implement a Program Start is:

1. Implement the :code:`initialize()` method:
   
   - fetch the :code:`IProcessStartEventBeanRuntime` and keep it in a member variable for later use
   - define the polling interval to check for new runs
   - (optional) read configuration parameters from custom widgets
  
2. Implement the :code:`poll()` method:
   
   - check for new runs and call the method :code:`fireProcessStartEventRequest()` of
     :code:`IProcessStartEventBeanRuntime` to start a new process instance

If you use an Axon Ivy Cluster, you may mark your implementation with the
:public-api:`IMultiNodeCapable </ch/ivyteam/ivy/process/beans/IMultiNodeCapable.html>` interface. 
This will enable your Program Start not only on the master node, but on all available nodes.


Custom configuration
~~~~~~~~~~~~~~~~~~~~

Very likely your Program Start implementation will accept configuration parameters
to define the local environment. For instance a system specific file path to look for files
being produced by a legacy system. 

We help you with these configs by providing an accessor to statically configured
element configuration via :code:`ch.ivyteam.ivy.process.extension.ProgramConfig`
which is provided in the :code:`initialize()` method.


.. include:: _programEditor.rst


Example implementation
~~~~~~~~~~~~~~~~~~~~~~~~~

.. literalinclude:: includes/process-samples/src/com/axonivy/wf/custom/ErpInvoice.java
      :language: java
      :linenos:


.. |element| image:: /_images/process-editor/elements/start-program.png
.. |add-button| image:: /_images/ui-icons/plus.svg
  :width: 2em
