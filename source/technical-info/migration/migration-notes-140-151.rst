.. _migrate-140-151:

Migrating from 14.0 to 15.1
===========================

EngineConfigCli
***************

We cleaned up the commands of the :ref:`engine-config-cli`. If you call the
EngineConfigCli in scripts or containers, adjust the calls as described below.

Command wait-for-db-server removed
----------------------------------

|tag-ops-removed|

The command :code:`wait-for-db-server` has been removed without replacement.
There should be no use case where this command is needed, because the Axon Ivy
Engine itself waits for the system database server at startup. Remove the call
from your scripts.

Command set-property replaced by set-config
-------------------------------------------

|tag-ops-changed|

The command :code:`set-property` has been replaced by :code:`set-config`. The
parameters are the same. Rename the command in your scripts:

.. code:: bash

    # before
    ./EngineConfigCli set-property Connector.HTTP.Port=8080

    # now
    ./EngineConfigCli set-config Connector.HTTP.Port=8080

Parameter tmpDir of migrate-engine replaced
-------------------------------------------

|tag-ops-changed|

The second parameter :code:`<tmpDir>` of the command :code:`migrate-engine` has
been replaced by the option :code:`--use-temp-config-dir`. The parameter was
misleading because it expected :code:`true` or :code:`false` instead of a
directory. The command now fails if you still provide it.

- If you provided :code:`true`, use the option :code:`--use-temp-config-dir`.
- If you provided :code:`false`, remove the parameter.

.. code:: bash

    # before
    ./EngineConfigCli migrate-engine /ivy true
    ./EngineConfigCli migrate-engine /opt/ivy/old-engine false

    # now
    ./EngineConfigCli migrate-engine --use-temp-config-dir /ivy
    ./EngineConfigCli migrate-engine /opt/ivy/old-engine

Databases
*********

HSQLDB replaced by H2
---------------------

|tag-project-changed| |tag-ops-changed|

The HSQLDB JDBC driver is no longer part of Axon Ivy. We ship the H2 JDBC driver
instead. The in-memory system database of the :ref:`demo-mode` now uses H2 as
well.

If your project uses HSQLDB as :ref:`external database <database-configuration>`,
for example for tests or demos, switch to H2 in the :file:`databases.yaml`:

.. code:: yaml

    # before
    Databases:
      myDb:
        Url: jdbc:hsqldb:mem:myDb
        Driver: org.hsqldb.jdbc.JDBCDriver

    # now
    Databases:
      myDb:
        Url: jdbc:h2:mem:myDb;DB_CLOSE_DELAY=-1
        Driver: org.h2.Driver

- Without :code:`DB_CLOSE_DELAY=-1`, H2 drops an in-memory database as soon as
  its last connection is closed.
- Check your SQL statements, because the SQL syntax of H2 differs from HSQLDB in
  some details.
- H2 cannot read the database files of HSQLDB. If you use a file-based HSQLDB
  database, export your data and import it into the new database.

If you have explicitly configured HSQLDB as system database in your
:file:`ivy.yaml`, remove that configuration. The Axon Ivy Engine then uses its
built-in in-memory system database.

User Interface
**************

JSP pages removed
-----------------

|tag-project-removed|

JSP pages are no longer supported. This affects your project if it contains
:file:`.jsp`, :file:`.jspx` or :file:`.jspf` files in the :file:`webContent`
directory or in the :ref:`CMS <CMS>`.

- The Axon Ivy Engine no longer executes JSP pages. Requests to these files are
  answered with the HTTP status 404.
- The process validation reports an error if an end page or a task switch
  element refers to a JSP page.
- The Public API class :code:`ch.ivyteam.ivy.page.engine.jsp.IvyJSP` has been
  removed.

There is no automatic conversion. Replace your JSP pages as follows and select
the new page in the affected process elements:

- If the page shows process data or uses the :code:`ivy` variable, create a
  :ref:`static JSF page <static-jsf-pages>` in the :file:`webContent/view`
  directory.
- If the page only has static content, use a plain HTML
  :ref:`web page <user-interface-web-page>`.

Before, in :file:`webContent/endPage.jsp`:

.. code:: jsp

    <%@ page import="ch.ivyteam.ivy.page.engine.jsp.IvyJSP"%>
    <jsp:useBean id="ivy" class="ch.ivyteam.ivy.page.engine.jsp.IvyJSP" scope="session"/>
    <html>
      <body>
        <%=ivy.cms.co("/myUri")%>
        <%=ivy.html.get("in.myString")%>
      </body>
    </html>

Now, in :file:`webContent/view/endPage.xhtml`:

.. code:: xml

    <html xmlns="http://www.w3.org/1999/xhtml" xmlns:h="jakarta.faces.html">
      <h:body>
        <h:outputText value="#{ivy.cms.co('/myUri')}" />
        <h:outputText value="#{ivyEndPage.data.myString}" />
      </h:body>
    </html>
