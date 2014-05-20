A collection of items that we believe should be described in documenting
the ERG's semantic analyses (see [ErgSemantics](ErgSemantics)).

# Basic Components of Semantic Analyses

Some fundamental aspects of the MRS approach to meaning representation
and its use in the ERG are independent of invididual semantic phenomena.
The (2, oe) [ErgSemantics/Basics](ErgSemantics_Basics) page aims to
define general terminology and introduce the relevant building blocks of
ERG semantics, i.e. our version of things one might find in any logical
representation language.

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

-   (?) [Apposition](ErgSemantics_Apposition): ‘appos’,

-   [Compounding](ErgSemantics_Compounding): ‘compound’,
    ‘compound\_name’, including titles and N-ed (J-N\_CRD-T\_C cuts
    across compounding and coordination)

-   [Conditionals](ErgSemantics_Conditionals): ‘if\_x\_then’

-   (2, dan) [Coordination](ErgSemantics_Coordination): ‘conj’

-   \(2\) [Ellipsis](ErgSemantics_Ellipsis): ‘ellipsis\_ref’ (‘Can I?’),
    ‘ellipsis\_expl’ (‘There's sun, isn't there?’)

-   (2, oe) [Foreign Expressions](ErgSemantics_ForeignExpressions):
    ‘fw\_seq’

-   (2, danf) [Fragments](ErgSemantics_Fragments): ‘unknown’

-   (2, oe) [Imperatives](ErgSemantics_Imperatives): ‘pron’ (plus
    SFORCE)

-   \(2\) [Implicit Locatives](ErgSemantics_ImplicitLocatives):
    (‘today’, ‘every time he arrives’): ‘loc\_nonsp’

-   (2, danf) [Implicit
    Quantification](ErgSemantics_ImplicitQuantification):
    'udef\_q', ‘proper\_q’, ‘pronoun\_q', 'number\_q'

-   (3, emily) [Instrumental
    Relatives](ErgSemantics_InstrumentalRelatives): ‘with\_p\_rel’

-   (danf) [Measure Phrases](ErgSemantics_MeasurePhrases):
    ‘measure\_rel’

-   (2, danf) [Nominalization](ErgSemantics_Nominalization):
    ‘nominalization’, including verbal and nominal gerunds as well as
    some non-gerunds and WH nominalization (need to look at relation to
    free relatives)

-   Non-Adverbial Clausal Modifiers: ‘subord’ (including depictives,
    participial modifiers, maybe some absolutives, and probably others)

-   Number Expressions: ‘num\_seq’ (for numeral juxtaposition)

-   \(2\) [Implicit Nominals](ErgSemantics_ImplicitNominals):
    ‘generic\_entity’

-   Parentheticals: ‘parenthetical’

-   Partitives: ‘part\_of’ (maybe related to One Anaphora)

-   (3, emily) [Quasi-Modal
    Infinitivals](ErgSemantics_QuasiModalInfinitivals): ‘eventuality’

-   Run-On Construction: ‘implicit\_conj’ (overlaps with coordiation,
    e.g. NP-CL\_INDEF\_C, CL-CL\_RUNON\_C); plus ‘unknown’ overlaps with
    fragments

-   Time Expressions: ‘of\_p’ ‘def\_explicit’ ‘def\_implicit’ (‘June
    third’, ‘Tuesday afternoon’)

-   Vocatives: ‘addressee’

# Approximation of Phenomenon Inventory from Lexical Types

-   Cardinal Adjectives and Number Names:

-   (Closed) Clausal Complements:

-   Color Adjectives and Names:

-   Comparatives:

-   Compositional Number Names:

-   (3, emily) [Control Relations](ErgSemantics_ControlRelations)

-   Degree Specification (of Quantifiers, e.g. ‘nearly all’, ‘almost but
    not quite every’): \[moved from high level concepts, because it
    seems more like a linguistic analysis\]

-   Existentials: ‘\_be\_v\_there’

-   Free Relatives: ‘free\_relative\_q’, ‘free\_relative\_ever\_q’

-   Generalized Quantifiers:

-   Identity Copulae: ‘\_be\_v\_id’, ‘\_be\_v\_nv’ (for nominal or
    clausal right-hand side arguments), ‘\_be\_v\_do’, ‘cop\_id’,
    ‘\_colon\_v\_id’

-   Modal Operators: ‘neg’, ‘\_can\_v\_modal’, ‘\_probable\_a\_1’, etc.

-   Possessives:

-   Proper Names:

-   WH Words:

-   Pro-verbs (do so):

-   Verb particle constructions:

# Other Semantic Phenomena

Besides phenomena that can be identified by looking for ‘interesting’
constructions or lexical rules, the following is an emerging list of
additional high-level semantic phenomena. \[NB: Pages in this section
are highly incomplete and may at this point contain only notes.\]

-   [Relative Clauses](ErgSemantics_RelativeClauses)

-   Resultatives (‘put the book in the box’, ‘make Abrams happy’, ‘have
    the report on my desk’)

-   Semantically Vacuous Lexemes (i.e. In-Semantics)

-   [Relational nouns](ErgSemantics_RelationalNouns)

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

# More Information

-   [ErgSemantics](ErgSemantics) main page

-   [How to cite this work](ErgSemantics_HowToCite)
