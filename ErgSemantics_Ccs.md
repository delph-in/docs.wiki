# Overview

This page provides a quick catalogue of ERS fingerprints for the
phenomena to be discussed at the [Comparative Computational
Semantics](WeSearch_Ccs) working meeting in Berlin in November 2014,
suitable for interactive exploration using the [WeSearch](WeSearch)
[Semantic Search Interface](http://wesearch.delph-in.net). The phenomena
are listed together with their fingerprints (in some cases, multiple
sets of fingerprints) and links to their ERG Semantic Documentation
pages. Copying and pasting the fingerprints into the Semantic Search
Interface will turn up all examples matching the fingerprints, which in
some cases also includes examples included to illustrate other
phenomena.

# Links

-   [Semantic Search Interface to the CCS
    Exemplars](http://wesearch.delph-in.net/esd/search.jsp): Find the
    sentences to be discussed at the working meeting

-   [Semantic Search Interface to
    DeepBank](http://wesearch.delph-in.net/esd/search.jsp): Explore the
    phenomena in a larger corpus of running text

-   [ERS Representations as One PDF
    File](http://svn.emmtee.net/trunk/uio/wesearch/ccs/erg/mrs.pdf)

-   [CCS Working Meeting Main Page](WeSearch_Ccs)

-   [ERG Semantic Documentation Main Page](ErgSemantics)

# Phenomena

## 1. (Closed) Clausal Complements

Primarily illustrated by items 101–109.

    ARG* h1]
    h2:[ARG0 e]
    { h1 =q h2 }

    nominalization[ARG0 x, ARG1 h]
    h:[ARG0 e]

[ERG Semantic Documentation: Propositional
Arguments](ErgSemantics_PropositionalArguments)

## 2. Coordination

Primarily illustrated by items 201–208.

Note: In this case the fingerprints we present on the ERG Semantic
Documentation page are anticipating some (technical) streamlining of the
analysis. Below are versions of the fingerprints that match the current
grammar (and the annotations we prepared for the working meeting).

    *_c[ARG0 x1, L-INDEX x2, R-INDEX x3]
    [ARG0 x2]
    [ARG0 x3]

    *_c[ARG0 e1, L-HNDL h2, R-HNDL h3]
    h2:[ARG0 e4]
    h3:[ARG0 e5]

[ERG Semantic Documentation: Coordination](ErgSemantics_Coordination)

## 3. Ellipsis

Primarily illustrated by items 301–304.

    ellipsis_ref[ARG1 x0]

    ellipsis_expl[ARG1 u0]

[ERG Semantic Documentation: Ellipsis](ErgSemantics_Ellipsis)

## 4. ‘Identity’ Copulae

Primarily illustrated by items 401–407.

    _be_v_id[ARG1 x1, ARG2 x2]
    h1:[ARG0 x1]
    h2:[ARG0 x2]
    { h3 =q h1, h4 =q h2 }

    cop_id[ARG1 x1, ARG2 x2]
    h1:[ARG0 x1]
    h2:[ARG0 x2]
    { h3 =q h1, h4 =q h2 }

    _be_v_nv[ARG1 x1, ARG2 h2]
    h3:[ARG0 x1]
    h2:[ARG0 e]
    { h4 =q h3 }

    _be_v_do[ARG1 x1, ARG2 h2]
    h3:[ARG0 x1]
    h4:[ARG0 e]
    { h2 =q h4, h5 =q h3 }

    _colon_nv[ARG1 x1, ARG2 h2]
    h3:[ARG0 x1]
    h2:[ARG0 e]
    { h4 =q h3 }

[ERG Semantic Documentation: Identity
Copulae](ErgSemantics_IdentityCopulae)

## 5. Nominalization

Primarily illustrated by items 501–506, but note that 503–506 are not
analyzed as nominalization in ERS (currently).

    h0:nominalization[ARG0 x, ARG1 h1]
    h1:[ARG0 e]

[ERG Semantic Documentation:
Nominalization](ErgSemantics_Nominalization)

## 6. Comparatives

Primarily illustrated by items 601-607.

    h:comp[ARG1 e]
    h:*_a*[ARG0 e]

[ERG Semantic Documentation: Comparatives](ErgSemantics_Comparatives)

## 7. Control Relations

Primarily illustrated by items 701–706, but note that 704–706 are not
analyzed as control in ERS (currently).

Note: In this case the fingerprints we present on the ERG Semantic
Documentation page are suggesting extensions to the fingerprint language
that are not currently supported in the search interface. Below is a
generalized version of the fingerprints that works with the present
interface.

    [ARG0 e1, ARG* x2, ARG* h3]
    h4:[ARG0 e5, ARG* x2]
    { h3 =q h4 }

[ERG Semantic Documentation: Control
Relations](ErgSemantics_ControlRelations)

## 8. Measure Phrases

Primarily illustrated by items 801–802; however, item 801 is not
included in our annotations and 802 is not (currently) treated as
involving a measure phrase.

    h0:measure[ARG0 e1, ARG1 e2, ARG2 x]
    h0:[ARG0 e2]
    h1:[ARG0 x]

[ERG Semantic Documentation: Measure
Phrases](ErgSemantics_MeasurePhrases)

## 9. Parentheticals

Primarily illustrated by items 901–903, but note that item 901 is
analyzed as apposition instead.

    h0:parenthetical[ARG1 i1, ARG2 h2]
    h0:[ARG0 i1]

[ERG Semantic Documentation:
Parentheticals](ErgSemantics_Parentheticals)

## 10. Relative Clauses

Primarily illustrated by items 1001–1011, though note that 1010 and 1011
are not treated as involving relative clauses on this analysis, and
1003, as a reduced (untensed) relative, is not matched by the
fingerprints below.

    h:[ARG0 x]
    h:[ARG0 e{TENSE tensed}]

    relative_mod

    h:with_p[ARG1 e, ARG2 x]
      h:[ARG0 e]
      h:[ARG0 x]

[ERG Semantic Documentation: Relative
Clauses](ErgSemantics_RelativeClauses)

[ERG Semantic Documentation: Instrumental
Relatives](ErgSemantics_InstrumentalRelatives)
