.. _microsoft-ad:

Microsoft Active Directory
==========================

The Axon Ivy Engine connects to the traditional Microsoft Active Directory via LDAP. In most cases,
it is sufficient to copy the template below and adjust the values.
However, there are many detailed settings that you can find in the reference. The
:ref:`Engine Cockpit <engine-cockpit-security-system-detail>`
offers a detailed configuration page to connect Microsoft Active Directory.


**Template**

.. literalinclude:: ../../../../../target/resources/includes/idp/msad/ivy-identity-provider-microsoft-ad.yaml
  :language: yaml
  :linenos:


**Reference**

.. literalinclude:: ../../../../../target/resources/includes/idp/msad/microsoft-ad-reference.yaml
  :language: yaml
  :linenos:


Exclude disabled accounts from synchronization
----------------------------------------------

The Microsoft Active Directory provider does not synchronize an account's enabled or
disabled state. Disabled accounts that match the search query therefore remain active
in Axon Ivy.

To prevent this, configure the LDAP search filter to exclude disabled accounts.
Users omitted from synchronization are automatically disabled in Axon Ivy and can
no longer log in.

.. warning::

   **Test your filter before applying it in production.**
   Previously synchronized users excluded by the updated query will be disabled in 
   Axon Ivy on the next synchronization run. Verify your filter in a test environment 
   or LDAP browser first to avoid unintended deactivation.

**Configuration**

Configure the ``UserFilter`` under the directory binding settings in your
``ivy.yaml`` (or via the Engine Cockpit under **Security Systems**).

The filter uses the standard Active Directory bitwise matching rule
:code:`1.2.840.113556.1.4.803` to verify that the :code:`ACCOUNTDISABLE` bit
(bit 2) is not set:

.. code-block:: yaml

  SecuritySystems:
    mySecuritySystem:
      IdentityProvider:
        Name: "microsoft-active-directory"
        Config:
          Binding:
            UserFilter: "(&(objectClass=user)(!(objectClass=computer))(!(userAccountControl:1.2.840.113556.1.4.803:=2)))"

.. note::

   If you already use a custom user search filter (e.g. filtering by group membership),
   combine your existing criteria with the check inside an ``(& ...)`` block:

   .. code-block:: none

      (&(yourExistingFilter)(!(userAccountControl:1.2.840.113556.1.4.803:=2)))
