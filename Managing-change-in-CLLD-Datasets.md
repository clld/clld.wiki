There are three general mechanisms to cope with change in datasets managed by CLLD apps:

1. Replacing the database wholesale, providing the old version as download.
1. Updating the data in the database using the support for versioned data, thus keeping the old version within the database.
1. Migrating the database using alembic, keeping the update scripts as paper-trail of the changes.

Combinations of these mechanisms are possible as well, e.g. Glottolog uses alembic update scripts to fix errata between major versions and replaces the database wholesale for a new major version.

For WALS it was desirable to keep track of changes within the database (as alternative to keeping the old versions running as separate applications), thus versioned data is used for the core entities, while peripheral data like country-data may be updated using alembic scripts.
