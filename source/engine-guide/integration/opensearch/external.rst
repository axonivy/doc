.. _opensearch-external:

External OpenSearch
-------------------

For systems with high load or when running Axon Ivy in a :ref:`cluster <cluster>`,
you may need to run an external OpenSearch instance. To do so, download and
install OpenSearch according to the docs of `OpenSearch
<https://opensearch.org>`__. 

We only support the versions of OpenSearch which are defined in :ref:`system
requirements <engine-system-requirements>`.

To integrate the Axon Ivy Engine with an external OpenSearch instance you need to
configure the :ref:`ivy-yaml`.

.. literalinclude:: ../../../../target/resources/includes/configuration/templates/ivy-external-opensearch.yaml
  :language: yaml
  :linenos:
