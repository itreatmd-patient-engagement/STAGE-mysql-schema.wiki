## Declarative Schema iTreatMD

This aims to simplify the iTreatMD installation and upgrade processes. Previously, developers had to write database scripts in PHP for each new version of iTreatMD. Various scripts were required for

* Installing and upgrading the database schema
* Installing and upgrading data
* Invoking other operations that are required each

Developers were required to fully understand what each install and upgrade script contained. They needed to account for this complexity when creating extensions.

The new declarative schema approach allows developers to declare the final desired state of the database and has the system adjust to it automatically, without performing redundant operations. Developers are no longer forced to write scripts for each new version. In addition, this approach allows data be deleted when a module is uninstalled.

To prepare a module for declarative schema, you must
* Develop a data patch and/or a schema patch
* Configure the declarative schema for your module
* Convert upgrade scripts to declarative schema (This step applies only to modules that have been released using upgrade scripts.)
* Once a module is converted to the declarative schema approach, it cannot be reverted to upgrade scripts.
