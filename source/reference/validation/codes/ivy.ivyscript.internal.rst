:orphan:

.. _validation-code-ivy.ivyscript.internal:

ivy.ivyscript.internal
----------------------

**Message:** ${name} is internal and should not be used

.. start: manual doc

**Description**

The referenced Java type, method, constructor or field is part of the internal API and is not intended for use in projects.

Internal APIs are implementation details and are not subject to the same backward compatibility guarantees as public APIs.
They may be changed or removed without prior notice, even between minor releases.
Using internal APIs may therefore cause projects to stop working after an Engine upgrade.

**How to fix**

* Replace the internal API usage with an equivalent :public-api:`public API </index.html>`, if available. 
* If no suitable public API exists, consider adapting your implementation to avoid relying on internal functionality.
* If using an internal API is unavoidable, you can suppress this warning:

  ``// ignore warning: internal``

  .. warning:: Suppressing the warning does not make the internal API supported or guarantee its compatibility across Engine releases. Only suppress this warning if the usage is intentional and you accept responsibility for maintaining compatibility.
