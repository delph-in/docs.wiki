The LexDB uses a PostgreSQL database to provide a source of lexical
items for client applications such as the LKB. This page provides a
description of the internal (but "public") database functions used by a
client connected to the LexDB. See also [LexDbInternals](LexDbInternals)
for some documentation on the structure of the database itself.

-   **check\_psql\_server\_version RETURNS SETOF text** Returns nothing
    if psql server version is compatible with the LexDB. Else returns
    message text.

-   **clear\_rev() RETURNS boolean**

    Empty *rev* and *rev\_key* tables. Register updated modstamp.

    Returns t.

-   **commit\_rev(user text) RETURNS boolean**

    Call as user lexdb.

    Update public schema with contents of *rev* and *rev\_key*. Register
    updated modstamp.

    Does NOT empty contents of *rev* and *rev\_key*. Call clear\_rev()
    as standard user to do this.

    Returns t.

-   **complete(field text, val text) RETURNS SETOF text**

    Returns possible completions of **val** amongst values taken by
    **field** in table *lex*.

-   **current\_timestamp() RETURNS text** Returns current timestamp.

-   **db\_owner() RETURNS text**

    Returns name of database owner (default lexdb).

-   **dump\_public\_rev\_rev\_key\_to\_tmp\_tmp\_key() RETURNS boolean**

    Places sorted copy of *rev* table in *tmp*. Places sorted copy of
    *rev\_key* in *tmp\_key*. These tables may then be accessed by the
    client (and placed in a file on client's local filesystem).

    Returns t.

-   **filter() RETURNS text**

    Returns filter of user (stored in *meta* table).

-   **initialize\_user\_schema() RETURNS boolean**

    Creates and initializes private schema for user. Registers schema in
    *public.meta*.

    Returns t if a new schema is created. If the schema already exists,
    or is the user is the database owner (lexdb), returns f.

-   **lex\_id\_set() RETURNS SETOF text**

    Returns set of *name* field values in *lex* table.

-   **lexdb\_version() RETURNS text**

    Returns lexdb\_version from *meta* table.

-   **list\_fld() RETURNS SETOF text**

    Returns (ordered) field names for *rev* tables.

-   **lookup\_general(field text, val text) RETURNS SETOF text**

    Returns set of *name* for records in which **field** has value
    **val**.

-   **lookup\_general\_null(text) RETURNS SETOF text**

    Returns set of *name* for records in which **field** is null.

-   **merge\_dfn\_from\_tmp\_dfn() RETURNS integer**

    Call as database owner.Tables *tmp\_dfn* must contain *dfn* entries
    to be merged. Returns number of new entries.

-   **merge\_public\_rev\_rev\_key\_from\_tmp\_tmp\_key() RETURNS
    integer**

    Call as database owner. Tables *tmp* and *tmp\_key* must contain
    *rev* and *rev\_key* entries to be merged.

    Updates *rev*/*rev\_key* tables to include all entries in
    *tmp*/*tmp\_key* fields. Register updated modstamp. Returns number
    of new entries.

-   **register\_modstamp() RETURNS text**

    Updates modstamp. Returns current timestamp.

-   **retrieve\_all\_entries() RETURNS SETOF rev**

    Returns contents of *lex*.

-   **retrieve\_entries\_by\_orthkey(**key **text) RETURNS SETOF rev**

    Returns entries in *lex* for with corresponding **key** in table
    *rev\_key*.

-   **retrieve\_entry(**name **text)**

    Returns entries in *lex* matching **name**.

-   **rev() RETURNS SETOF rev**

    Returns contents of *rev* table.

-   **semi\_extra() RETURNS SETOF semi\_extra**

-   **semi\_frame() RETURNS SETOF semi\_frame**

-   **semi\_pred() RETURNS SETOF semi\_pred**

-   **semi\_var() RETURNS SETOF semi\_var** Returns contents of
    corresponding table.

-   **return\_field\_info(**schema **text,**table **text) RETURNS SETOF
    attname\_typename\_atttypmod**

    Returns psql database internal field definitions for
    **schema**.**table**.

-   **rev\_key\_p() RETURNS boolean**

    Returns f if *rev\_key* is empty.

-   **rev\_new() RETURNS SETOF rev**

    Returns contents of *rev\_new* table. This table is populated with
    new entries merged on calling the function
    **merge\_public\_rev\_rev\_key\_from\_tmp\_tmp\_key()**.

-   **semi\_out\_of\_date() RETURNS SETOF rev**

    Returns set of entries in *lex* for which entries in the *semi\_...*
    tables are either stale or do not exist.

-   **semi\_setup\_pre() RETURNS boolean**

-   **semi\_setup\_post() RETURNS boolean**

    Set up the *semi\_...* tables.

-   **semi\_up\_to\_date\_p() RETURNS boolean**

    Returns t if all entries in the *semi\_...* tables are up to date.
