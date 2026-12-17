.. _static-jsf-pages:

Static JSF Pages
================

It is possible to use JSF (XHTML) pages outside of a normal :ref:`user-dialogs`.
If you want such a static JSF page, you can create a new subfolder :file:`view`
inside the :file:`webContent` directory. The concept is mostly the same as
described in :ref:`html-dialogs`. When accessed directly, these pages run on an
application and process model without a case or task.

Because these pages are outside of a normal :ref:`user-dialogs` structure, they
cannot access dialog data or logic classes directly. If you need application
logic or data outside the workflow end-page context, implement **ManagedBeans**
(see :ref:`html-dialog-managed-beans`) to provide it.

.. warning::

   It is not possible to use :ref:`html-dialog-component` inside of static JSF
   pages. However, when a static XHTML page is used as a workflow end page, the
   workflow data is available to the page.


Access Static Pages
-------------------

**URL**

To access these pages with a browser you need to call
``http://<servername>:<port>/<application>/faces/view/<project>/<xhtml
file in webContent/view>``. Assuming that you have a XHTML page with the name
test.xhtml in your :file:`webContent/view` folder, an <application name> App and
a <project> Project, you can call the URL
``http://localhost:8080/App/faces/view/Project/test.xhtml`` to get your static
JSF page.
The recommended way to create the static JSF page URL is to use the
``Ivy.html().viewLink(String viewPath)`` method.

.. note::
   
   Please note that any page located within the folder :file:`webContent/view`
   is accessible via this static URL. So you should only have pages in this location
   which are fully functional (i.e., no template pages), and you should secure them
   via a login page.


**EndPage**

If you want to call a static JSF page from an Axon Ivy process, you can
implement a :ref:`End Page <process-element-end-page>`, :ref:`Task Switch
Gateway <process-element-task-switch-gateway>` or :ref:`Task Switch Event
<process-element-task-switch-event>` element and choose the XHTML file as its
end page. On this request, the ``ivyEndPage`` bean provides the ended task, its
case, and the process data. To let the XHTML editor validate and complete
expressions against the process data, add a type-hint comment with the fully
qualified name of its data class. For example, if ``my.process.Data`` has a
``person`` field with a ``name`` field, you can render all three values like
this:

.. code-block:: xml

   <h:body xmlns:h="jakarta.faces.html">
     <h:outputText value="Task: #{ivyEndPage.task.name}" />
     <h:outputText value="Case: #{ivyEndPage.case.name}" />
     <!-- ivyEndPage.data: my.process.Data -->
     <h:outputText value="Name: #{ivyEndPage.data.person.name}" />
   </h:body>

The task and case are available when the page is opened as a workflow end page;
they are not available when the static page is opened directly by its URL.
