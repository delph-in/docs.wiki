The LexDB uses a PostgreSQL database to provide a source of lexical
items for client applications such as the LKB. This page provides a
description of the internal (but "public") database functions used by a
client connected to the LexDB. See also [LexDbInternals](LexDbInternals)
for some documentation on the structure of the database itself.

# check\_psql\_server\_version RETURNS SETOF text

Returns nothing if psql server version is compatible with the LexDB.
Else returns message text.

# clear\_rev() RETURNS boolean

Empty *rev* and *rev\_key* tables. Register updated modstamp.

Returns t.

# commit\_rev(user text) RETURNS boolean

Call as user lexdb.

Update public schema with contents of *rev* and *rev\_key*. Register
updated modstamp.

Does NOT empty contents of *rev* and *rev\_key*. Call clear\_rev() as
standard user to do this.

Returns t.

# complete('''field''' text,'''val''' text) RETURNS SETOF text

Returns possible completions of **val** amongst values taken by
**field** in table *lex*.

# current\_timestamp() RETURNS text

Returns current timestamp.

# db\_owner() RETURNS text

Returns name of database owner (default lexdb).

# dump\_public\_rev\_rev\_key\_to\_tmp\_tmp\_key() RETURNS boolean

Places sorted copy of *rev* table in *tmp*. Places sorted copy of
*rev\_key* in *tmp\_key*. These tables may then be accessed by the
client (and placed in a file on client's local filesystem).

Returns t.

# filter() RETURNS text

Returns filter of user (stored in *meta* table).

TO DO...

-   initialize\_user\_schema lex\_id\_set lexdb\_version list\_fld
    lookup\_general lookup\_general\_null lookup\_word
    merge\_dfn\_from\_tmp\_dfn
    merge\_public\_rev\_rev\_key\_from\_tmp\_tmp\_key mneum\_f\_map
    orthography\_set register\_modstamp retrieve\_all\_entries
    retrieve\_entries\_by\_orthkey retrieve\_entry retrieve\_head\_entry
    retrieve\_private\_revs retrieve\_semi\_extra retrieve\_semi\_frame
    retrieve\_semi\_pred retrieve\_semi\_var return\_field\_info2
    rev\_key\_p rev\_new semi\_out\_of\_date semi\_setup\_post
    semi\_setup\_pre semi\_up\_to\_date\_p

------------------------------------------------------------------------

:warning:
