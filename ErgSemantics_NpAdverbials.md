# ESD Test Suite Examples

    The dog barks every day.
    Browne arrived the day of the garden dog.
    The dog barks there.
    The day the dog barked arrived.
    The meeting that day was local.

# Linguistic Characterization

English has a variety of expressions which express the location of an
entity or event in time or space but which do not specify any particular
relationship between the entity/event and the location. These
expressions include temporal modifiers, such as *now*, *when*, *every
day*, *the day after you met Sandy* as well as locative ones including
*here*, *there* and *where*. In the semantics, we characterize these
expressions as introducing both an entity (and its associated
quantifier) which denotes the location which the event is related to and
an EP with the predicate loc\_nonsp relating the event to that entity.
Another characteristic construction where a spatio-temporal modifier can
appear without an overt mark of the type of location relation is in
relative clauses whose head noun functions as a modifier within the
relative clause.

# Motivating Examples

This analysis involves a certain amount of ‘decomposition’ in the
semantics; the alternative would be to have predicate symbols such as
today\_n or here\_n which directly take events as the value of their
ARG1. The decomposition is motivated on the basis of the parallelism to
examples with prepositions contributing EPs analogous to loc\_nonsp:

-   *The dog barked on Tuesday.*/*The dog barked every Tuesday.*

-   *The dog barks in the morning.*/*The dog barks every morning.*

-   *The dog barked in the yard.*/*The dog barked there.*

Furthermore, while a lexical, non-decomposed analysis could in principle
be given to forms such as *today*, this analysis does not scale to
phrasal modifiers appearing the same use or to the relative clause
examples:

-   *We arrived <span class="u">the week after the storm</span>.*

-   *The day the dog barked arrived.*

Examples like the following show that the modified element can also be
an entity (not just an event):

-   *Exports increased 4% from the same period <span class="u">last
    year</span> to $50 billion.* \[Attested example, WSJ\]

# MRS Fingerprints

    loc_nonsp(ARG1 i1, ARG2 x2)

# Interactions

# Reflections

-   The expressions that give rise to loc\_nonsp are analyzed
    syntactically as either lexical PPs (e.g. *here*) or noun phrases
    (e.g. *today*, *the day of the first meeting*) which are of a class
    that can be pumped to PP. In the latter case, the loc\_nonsp EP is
    contributed by the phrase structure rule that builds the PP out of
    the NP. Similarly, in the relative clause examples, the loc\_nonsp
    is introduced by a syntactic construction.

-   loc\_nonsp also appears in the decomposed meanings assigned to
    expressions such as *earlier* and *overseas*.

# Open Questions

-   Could on\_p\_temp et al be generalized to loc\_nonsp?

-   ERG (1212) doesn't parse *Browne arrived the tobacco garden day.*
    Are noun-noun compounds not the sort of thing that can take a word
    of the *day* type and make it into a phrase that can function as a
    loc\_nonsp modifier?

# Grammar Version

-   1212

# More Information

-   [ErgSemantics](ErgSemantics) main page

-   [Inventory](ErgSemantics_Inventory) of semantic phenomena (to be)
    documented

-   [How to cite this work](ErgSemantics_HowToCite)
