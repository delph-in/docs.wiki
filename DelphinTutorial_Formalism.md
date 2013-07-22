# HPSG: Head-Driven Phrase Structure Grammar

# MRS: Minimal-Recursion Semantics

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
