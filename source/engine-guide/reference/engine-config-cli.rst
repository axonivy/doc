.. _engine-config-cli:

EngineConfigCli
===============

The console program **EngineConfigCli** configures an Axon Ivy Engine from the
command line. Use it to automate the setup of an engine, e.g., in scripts or
containers. If you prefer a user interface, use the :ref:`setup-wizard` or the
:ref:`migration-wizard` instead.

You find the program in the :file:`bin` directory of the Axon Ivy Engine:

.. code:: bash

    ./EngineConfigCli <command> [options] [parameters]


Commands
--------

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Command
     - Description
   * - :ref:`config-db <engine-config-cli-config-db>`
     - Configures the connection to the system database
   * - :ref:`create-db <engine-config-cli-create-db>`
     - Creates the configured system database
   * - :ref:`drop-db <engine-config-cli-drop-db>`
     - Drops the configured system database
   * - :ref:`create-admin <engine-config-cli-create-admin>`
     - Creates or updates an administrator
   * - :ref:`set-config <engine-config-cli-set-config>`
     - Sets one or multiple configurations
   * - :ref:`migrate-engine <engine-config-cli-migrate-engine>`
     - Migrates an old Axon Ivy Engine installation
   * - :ref:`migrate-project <engine-config-cli-migrate-project>`
     - Migrates Axon Ivy projects to the latest version

Run the program without a command to list all available commands.


Options
-------

The following options are available for every command:

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Option
     - Description
   * - ``-h``, ``--help``, ``help``
     - Shows the help of the command, e.g., ``EngineConfigCli config-db help``
   * - ``-v``, ``--verbose``
     - Sets the log level to info. The default log level is warn.
   * - ``-d``, ``--debug``
     - Sets the log level to debug
   * - ``-q``, ``--quiet``
     - Suppresses normal output. Only errors are shown.


.. _engine-config-cli-config-db:

config-db
---------

Configures the connection to the system database in :ref:`ivy-yaml`. You need to
provide the JDBC driver, the connection URL, the user, and the password. You can
add further connection properties in the format ``key=value``.

.. code:: bash

    ./EngineConfigCli config-db org.postgresql.Driver \
    jdbc:postgresql://localhost:5432/AxonIvySystemDatabase \
    dbuser password

Run ``EngineConfigCli config-db help`` to get an example for each supported
database system.


.. _engine-config-cli-create-db:

create-db
---------

Creates the system database. Configure the connection with
:ref:`config-db <engine-config-cli-config-db>` first.

.. code:: bash

    ./EngineConfigCli create-db

You can provide creation parameters in the format ``key=value``, e.g., for
Oracle:

.. code:: bash

    ./EngineConfigCli create-db tablespaceName=<OracleTablespace> admin=<admin> password=<password>


.. _engine-config-cli-drop-db:

drop-db
-------

Drops the configured system database. You need to provide the credentials of a
database user with the permission to drop the database.

.. code:: bash

    ./EngineConfigCli drop-db <db-admin-user> <db-admin-password>

.. warning::
  This command deletes all data in the system database.


.. _engine-config-cli-create-admin:

create-admin
------------

Creates an administrator or updates an existing one. The full name and the email
address are optional. See also :ref:`engine-administrators`.

.. code:: bash

    ./EngineConfigCli create-admin admin <password> "Full Name" info@example.com


.. _engine-config-cli-set-config:

set-config
----------

Sets one or multiple configurations in :ref:`ivy-yaml`.

.. code:: bash

    ./EngineConfigCli set-config Connector.HTTP.Enabled=true Connector.HTTP.Port=8080


.. _engine-config-cli-migrate-engine:

migrate-engine
--------------

Migrates the configuration, data, and databases of an old Axon Ivy Engine
installation to the new Axon Ivy Engine. Run the command in the new engine and
provide the directory of the old one. The old engine must be stopped. Consult the
:ref:`migration` chapter before you migrate an engine.

.. code:: bash

    ./EngineConfigCli migrate-engine /opt/ivy/old-engine

If you install the new engine in the same place as the old one (in-place
migration), the command changes the existing configuration files. This does not
work if these files are read-only, which is common in container environments. In
this case, use the option ``--use-temp-config-dir``:

.. code:: bash

    ./EngineConfigCli migrate-engine --use-temp-config-dir /ivy

The migrated configuration files are then written to the directory
:file:`work/engine-migration-configuration`. After the migration, you must
manually add these files to the configuration of the engine.


.. _engine-config-cli-migrate-project:

migrate-project
---------------

Migrates one or multiple Axon Ivy projects to the latest version. Provide the
relative or absolute paths to the project directories.

.. code:: bash

    ./EngineConfigCli migrate-project /dev/myApp/projectA ../myApp/projectB


.. _engine-config-cli-deprecated:

Deprecated Usages
-----------------

Since Axon Ivy Engine 14.0.4, the following usages are deprecated. They still
work, but log a warning and will be removed in a future version. Adjust your
scripts and containers:

.. list-table::
   :header-rows: 1
   :widths: 45 55

   * - Deprecated
     - Replacement
   * - ``set-property <key=value>``
     - ``set-config <key=value>``
   * - ``migrate-engine <oldEngineDir> true``
     - ``migrate-engine --use-temp-config-dir <oldEngineDir>``
   * - ``migrate-engine <oldEngineDir> false``
     - ``migrate-engine <oldEngineDir>``
   * - ``wait-for-db-server``
     - None. The Axon Ivy Engine itself waits for the system database server at
       startup.
