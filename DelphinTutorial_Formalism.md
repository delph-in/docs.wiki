# HPSG: Head-Driven Phrase Structure Grammar

# MRS: Minimal-Recursion Semantics

MRS (Copestake et al 2005) is a system of semantic representations which
designed to support flexible underspecification, notably of **quantifier
scope**. These underspecified representations can be taken as a
description language for other kinds of semantic representations, e.g.,
predicate logic with generalized quantifiers.

The semantic information associated with a node in a parse tree is
called **an MRS**. An MRS consists of a bag (implemented as a list) of
**elementary predications** (also called **eps**). Each ep has a
**label** (aka **handle**), a **predicate symbol** (or **PRED** or
**rel**) and a list of **arguments**. One of those arguments is
distinguished as the **characteristic variable** (an **index**, which
can be either an **event** variable or a **referential index**,
depending on the type of the ep). The value of the other arguments may
be:

-   the characteristic variable of another ep,

-   the label of another ep,

-   or a handle related via a handle constraint to the label of another
    ep

-   a **semarg** (index or handle) not linked elsewhere in the structure

The [formatting conventions](RmrsPos) for predicate symbols allow them
to encode **lemma**, **part of speech**, and additional **coarse sense
distinctions** as well as distinguishing between **lexical predicates**
(associated with particular lexical entries) and **grammar predicates**
(or **gpreds**) introduced by grammatical rules.

Note that DELPH-IN grammars typically do not make sense distinctions in
MRS predicate symbols unless the sense distinction correlates with
morphosyntactic differences between lexical entries.

\[TODO: Create graphic with a short MRS with the various pieces
labeled.\]

\[TODO: Explain MRS, RMRS, DMRS, and EDS.\]

While MRS in the first instance is a formalism, the name can also be
taken to refer to the collection of analyses that have been developed
using this formalism, the vast majority of which are encoded in DELPH-IN
grammars, especially the [ERG](ErgTop). Documentation of these analyses
is under way (see [ErgSemantics](ErgSemantics)), and the analyses are
often the topic of [discussion](RmrsDiscussions) at DELPH-IN summits and
smaller meetings.

# DTFS: DELPH-IN Typed Feature Structure Logic

One of the early accomplishments of DELPH-IN partners was agreement on a
joint reference formalism (i.e. a ‘designer logic’ for typed feature
structures), blending elements of the formalisms proposed in Carpenter
(1992), Copestake (1992), and Krieger & Schäfer (1994). The joint
descriptive formalism can be informally characterized as a closed-world,
conjunctive-only, multiple inheritance type system that enforces strong
typing and strict appropriateness, but allows types to be associated
with arbitrary (complex) constraints that are inherited and applied both
at compilation and at run-time (e.g. when two types unify to a more
specific, constraint-introducing subtype). HPSG well-formedness
principles, immediate dominance schemata, and constituent ordering
constraints are all spelled out in the type hierarchy (and cross-
multiplied), yielding a set of phrase structure schemata that can be
interpreted as rewrite rules over complex (typed feature structure)
categories by a suitable parser or generator.

# REPP: RegularExpression-Based Pre-Processing

# VPM: Variable Property Mapping
