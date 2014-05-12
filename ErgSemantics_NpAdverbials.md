# ESD Test Suite Examples

Original:

    The dog barks now.
    The dog barked every day.
    When did the dog bark?

Proposed:

    The dog barks every day.
    When did the dog bark?
    Where did the dog bark?
    The dog barks there.

# Linguistic Characterization

English has a variety of expressions which express a location an event
in time or space but which do not specify any particular relationship
between the event and the location. These expressions include temporal
modifiers, such as *now*, *when*, *every day* as well as locative ones
including *here*, *there* and *where*. In the semantics, we characterize
these expressions as introducing both an entity (and its associated
quantifier) which denotes the location which the event is related to and
an EP with the predicate loc\_nonsp relating the event to that entity.

# Motivating Examples

This analysis involves a certain amount of ‘decomposition’ in the
semantics; the alternative would be to have predicate symbols such as
today\_n or here\_n which directly take events as the value of their
ARG1. The decomposition is motivated on the basis of the parallelism to
examples with prepositions contributing EPs analogous to loc\_nonsp:

-   *The dog barked on Tuesday.*/*The dog barked every Tuesday.*

-   *The dog barks in the morning.*/*The dog barks every morning.*

-   *The dog barked there.*/*The dog barked in the yard.*

# MRS Fingerprints

    loc_nonsp(ARG1 e1, ARG2 x2)

# Interactions

# Reflections

-   The expressions that give rise to loc\_nonsp are analyzed
    syntactically as either lexical PPs (e.g. *here*) or noun phrases
    (e.g. *today*) which are of a class that can be pumped to PP. In the
    latter case, the loc\_nonsp EP is contributed by the phrase
    structure rule that builds the PP out of the NP.

# Open Questions

-   This phenomenon needs a new name, since loc\_nonsp isn't restricted
    to NP adverbials. Ideas?

-   I also think we want a different set of testsuite examples (proposal
    above).

-   Is it true that most of these are temporal rather than locative?

-   Could on\_p\_temp et al be generalized to loc\_nonsp?

# Grammar Version

-   1212

# More Information

-   [ErgSemantics](ErgSemantics) main page

-   [Inventory](ErgSemantics_Inventory) of semantic phenomena (to be)
    documented

-   [How to cite this work](ErgSemantics_HowToCite)
