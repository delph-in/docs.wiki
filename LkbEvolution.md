# Detailed Development Log of Code Changes

This page is intended as a relatively technical log of changes to the
LKB source code, in a sense a condensed summary of the CVS revision
history. LKB developers will likely find this information most
interesting, but it may also help some users to stay up-to-date on
latest LKB development.

## Fri Nov 26 15:16:31 GMT 2004

Redwoods-style MRS banking::

-   discriminant extraction, storage in \[incr tsdb()\], and the CLIM
    and HTML UIs now support comparison and annotation of sets of MRSs;
    discriminants in this mode are triples extraced from the
    (handle-free) elementary dependency view

    on MRSs, either of the form (*predicate*, *role*, *predicate*) or
    (*predicate*, *property*, *value*), where the latter form implicitly
    assumes that the specific property occurs in the ARG0 of the first
    *predicate*.
