# ESD Test Suite Examples

    Abrams arrived, the dog barked.
    Abrams arrived, no doubt.

# Linguistic Characterization

The ERG returns one MRS representation per analysis per input. That is,
even if the input is linguistically best analyzed as two separate
sentences (or sentence fragments) which have been stuck together, the
ERG still needs to produce a single, connected MRS representation for
any analysis of the input. In order to handle these cases, the ERG
introduces an EP with the predicate implicit\_conj, treating the run-on
as the coordination of two utterances (or recursively, of more).

# Motivating Examples

# MRS Fingerprints

    implicit_conj(ARG0 e1, ARG1 h2, ARG2 h3)
    h2:_(ARG0 e4)
    h3:_(ARG0 e5)

# Interactions

-   When part of a run-on consists of a sentence fragment, the
    [fragment](ErgSemantics_Fragments) rules are also invoked, leading
    to unknown mediating between the implicit\_conj predication and the
    internal semantics of the fragment constituent. It follows that the
    coordination involved in run-on constructions is always non-nominal
    coordination.

# Reflections

# Open Questions

-   I'm not sure this should actually be seen as a separate phenomenon
    semantically, since the fingerprints are just a subset of those
    found on the coordination page. Maybe put an abbreviated version of
    this on that page instead?

# Expert External Commentary

# Grammar Version

-   1212, but forward looking in role names.

# References

# More Information

-   [ErgSemantics](ErgSemantics) main page

-   [Inventory](ErgSemantics_Inventory) of semantic phenomena (to be)
    documented

-   [How to cite this work](ErgSemantics_HowToCite)
