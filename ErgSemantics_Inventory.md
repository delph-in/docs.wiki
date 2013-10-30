A collection of items that we believe should be described in documenting
the ERG's semantic analyses (see [ErgSemantics](ErgSemantics)).

# Basic Components of Semantic Analyses

Should introduce all relevant pieces (and fundamental relations among
them). \[Things you might find in any logical representation language;
our version of them.\]

-   Types of Semantic Variables

-   Intrinsic Arguments

-   Parameterized Relations (e.g. CARG on proper nouns or numbers)

-   Non-Scopal Arguments

-   Scopal Arguments

-   Quantification

-   Logical Conjunction (e.g. Intersective Modifiers)

-   Scopal Operators

# High-Level Phenomena

The following list of candidate semantic phenomena originates from a
two-step process. First, grammar entities (rules or lexical entries)
were automatically inspected for indicators of ‘interesting’ semantic
properties (via the discovery procedure described on the
[ErgSemantics](ErgSemantics) page) and grouped by their semantic
synopses, i.e. the EP or set of EPs they contribute. Second, this list
was paired with examples from the Redwoods Treebank instantiating the
grammar entities in question.

Reasoning over the grouping of grammar entitities and corresponding
linguistic examples, we distilled the following list of semantic
phenomena, of which many correspond to one ‘cluster’ of grammar entities
with identical (or very similar) synopses.

-   [Apposition](ErgSemantics_Apposition): ‘appos’, ‘appos’ ‘udef\_q’

-   [Compounding](ErgSemantics_Compounding): ‘compound’,
    ‘compound\_name’, variants with zero or one extra ‘udef\_q’,
    including titles and N-ed (J-N\_CRD-T\_C cuts across compounding and
    coordination)

-   Conditionals: ‘\_if\_x\_then’

-   Coordination: ‘implicit\_conj’+ (need to look for relevant internal
    sub-divisions); one relevant sub-type ‘my friend and colleague' with
    ‘id’);

-   Ellipsis: ‘ellipsis\_ref’ (‘Can I?’), ‘ellipsis\_expl’ (‘There's
    sun, isn't there?’)

-   Foreign Expressions: ‘fw\_seq’

-   Fragments: ‘unknown’ (optional ‘udef\_q’)

-   [Imperatives](ErgSemantics_Imperatives): ‘pronoun\_q’ ‘pron’ (plus
    SFORCE)

-   Implicit Quantification (of singulars as well as plural/mass, also
    names): Implemented by many separate cx which are also implementing
    other phenomena (compounding, appos, ...)

-   Instrumental Relatives: ‘with\_p\_rel’

-   [Is-To Construction](ErgSemantics_IsTo): ‘eventuality’

-   Measure Phrases: ‘measure\_rel’ ‘udef\_q’

-   Nominalization: ‘nominalization’ (optional ‘udef\_q’), including
    some non-gerunds and WH nominalization (need to look at relation to
    free relatives)

-   Non-Adverbial Clausal Modifiers: ‘subord’ (including depictives,
    participial modifiers, maybe some absolutives, and probably others)

-   NP Adverbials (‘today’, ‘three days’ ‘every time he arrives’):
    ‘loc\_nonsp’

-   Number Expressions: ‘num\_seq’ ‘udef\_q’ (for numeral juxtaposition)

-   One Anaphora: ‘generic\_entity’ (with or without ‘udef\_q’) (check
    H&P)

-   Parentheticals: ‘parenthetical’ (with or without ‘udef\_q’)

-   Partitives: ‘part\_of’ (with or without ‘udef\_q’) (maybe related to
    One Anaphora)

-   Run-On Construction: ‘implicit\_conj’ (overlaps with coordiation,
    e.g. NP-CL\_INDEF\_C, CL-CL\_RUNON\_C); plus ‘unknown’ overlaps with
    fragments

-   Time Expressions: ‘of\_p’ ‘def\_explicit’ ‘def\_implicit’ (‘June
    third’, ‘Tuesday afternoon’)

-   Unexpressed Quantifiers: ‘number\_q’, ‘proper\_q’, ‘udef\_q’
    (including ones introduced by coordination constructions) (including
    cardinal adjectives: NUM\_DET\_C)

-   Vocatives: ‘addressee’

# Approximation of Phenomenon Inventory from Lexical Types

-   Cardinal Adjectives and Number Names:
-   (Closed) Clausal Complements:
-   Color Adjectives and Names:
-   Comparatives:
-   Compositional Number Names:
-   Control Relations:
-   Degree Specification (of Quantifiers, e.g. ‘nearly all’, ‘almost but
    not quite every’): \[moved from high level concepts, because it
    seems more like a linguistic analysis\]
-   Existentials: ‘\_be\_v\_there’
-   Generalized Quantifiers:
-   Identity Copulae: ‘\_be\_v\_id’, ‘\_be\_v\_nv’ (for nominal or
    clausal right-hand side arguments), ‘\_be\_v\_do’, ‘cop\_id’,
    ‘\_colon\_v\_id’
-   Modal Operators: ‘neg’, ‘\_can\_v\_modal’, ‘\_probable\_a\_1’, etc.
-   Proper Names:
-   WH Words:
-   Pro-verbs (do so):

# Other Semantic Phenomena

Besides phenomena that can be identified by looking for ‘interesting’
constructions or lexical rules, the following is an emerging list of
additional high-level semantic phenomena

-   [Relative Clauses](ErgSemantics_RelativeClauses)

-   Resultatives (‘put the book in the box’, ‘make Abrams happy’, ‘have
    the report on my desk’)

-   Semantically Vacuous Lexemes (i.e. In-Semantics)

# Quasi-Semantic Phenomena

These are phenomena which are (currently) reflected in the MRS, but
which either aren't directly about truth conditions or represent a way
to create connected MRSs in the absence of syntactic analyses which
would lead to the expected representations.

-   Idiomatic Determinerless PPs: ‘idiom\_q\_i’
-   It-Clefts: ‘\_be\_v\_itcleft’
-   Focus Movement: ‘focus\_d’
-   Passivization: ‘p\_arg\_d’
-   Relative Clause Extraposition: ‘relative\_mod’ (arguably should be
    fully parallel to non-extraposed relative clauses)
-   Tag Questions: ‘ne\_x’ ‘id’
