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
