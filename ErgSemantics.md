# Background

In an informal, grass-roots development (with partial support from the
[WeSearch](WeSearch) project) this is an attempt at working towards an
‘encyclopedia’ of semantic analyses developed in the ERG, i.e. what one
might call documentation of the downstream interface.

This pages and its descendants, for the time being at least, represent
work in progress.

# Fundamentals

# Discovery Procedure

We developed a discovery procedure which starts from **grammar
entities** (phrase structure rules, lexical rules, and lexical types) in
the current version of the ERG to enable a data-driven exploration of
semantic phenomena which have received treatments in the ERG to date.
The discover procedure starts by identifying grammar entities which are
likely to contribute to the composition of semantic representations that
go beyond the basics. In the case of phrase structure rules and lexical
rules, we identified all instances with non-empty C-CONT.RELS values. In
the case of lexical types, we found all those which matched at least one
of these properties:

-   More than one ep in CONT.RELS
-   At least one ep in CONT.RELS has at least one scopal argument

(We planned to also look for those with CARG and gpreds, but this hasn't
happened yet.) Each extracted grammar entity is associated with a
**signature**, for now just the set of PRED values in the eps in its
RELS list.

We then took the grammar entities and created rough **clusters** based
on shared signatures, clustering only within broad grammar entity class
(phrase structure rules/lexical rules/lexical types). While it might be
more informative to extend the sets of eps to a more proper semantic
**signature**, this was not done in the first pass.

Once the grammar entities and clusters were extracted, we indexed the
existing collection of Redwoods corpora + [DeepBank](DeepBank) for all
grammar entity types. This enabled us to extract examples for each
grammar entity of interest. These lists of examples include the three
shortest available across the Redwoods corpora, plus all examples from
the mrs test suite. Working from the phrase structure and lexical rule
clusters and their associated examples, we produced an initial set of
proposed phenomena to document (on the
[inventory](ErgSemantics_Inventory) page). Among the phenomena, we found
a few types of information in the MRS which we believe to be MRS-based
encodings of quasi-semantic or para-semantic phenomena. These are listed
separately.

This procedure seems to have been effective for the rules, but less so
for the lexical types. We looked some at the clusters and examples for
lexical types, and from there were able to extract a non-exhaustive list
of phenomena as well as a candidate set of basic components of semantic
analyses which should be documented. These, too, are noted on the
[inventory](ErgSemantics_Inventory) page.

## Notes on script files

As of 8-feb-2013, the scripts implementing the automated parts of the
discovery procedure are in the shared/esd repository on
lemur.ling.washington.edu, in discovery.lisp, find\_short\_ex.py, and
collate\_short\_ex.py. (The facilities for indexing treebanks by grammar
entity are part of a different code base.) It is expected that the
discovery.lisp code could be refined and integrated into the SEM-I code
base. The python scripts need to be made more robust.

# ERG Semantic Documentation (ESD) Test Suite

# How to Cite this Work

# Links

-   [The emerging inventory](ErgSemantics_Inventory)

-   [Some rough notes](ErgSemantics_Notes)

-   [Documentation template](ErgSemantics_Template)

# References
