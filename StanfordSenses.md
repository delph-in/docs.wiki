# Sense Distinctions, Valence Alternations, Nominalizations, and Everything

Even if ‘standardization’ of meaning representations may be an evasive
goal, for the time being, we might move forward by being (more) explicit
about design goals for ‘deep’ (grammatical) analysis, levels of
ambition, and criteria used in making these decisions. Assuming a
‘conceptual’ (abstract, semantics-oriented) interface to grammatical
analysis, i.e. some kind of meaning representation, many of the
decisions involved are about the (semantic) ‘lexicon’—the inventory of
predicates or concepts and the associated argument positions or labels.

Following are some examples of design decisions embodied in the ERG; we
have long felt ‘proud’ of some of these, while we keep debating whether
and how to revise others at regular intervals. As an overall guiding
principle, we assume that the interface to grammatical analysis should
(a) include all information that is constrained by grammar (i.e.
distinctions which can be argued to be grammaticized); (b) normalize
highly (i.e. abstract away from details of surface syntax), such that
close paraphrases lead to comparable or identical structures; and (c)
minimize ambiguity, i.e. not make ‘unnecessary’ distinctions, where
these do not correspond to grammatical contrasts.

As a corollary of principle (b), valence alternations like the dative
shift or passivization are normalized (in the ERG), for example. But how
far can one push this? What about other such relationships, e.g. the
conative, body-part possessor ascension, *swarm*, or *spray–load*
alternations?

-   (1a) She hit the door.
-   (1b) She hit at the door.
-   (2a) I touched your shoulder.
-   (2b) I touched you on the shoulder.
-   (3a) Linguists swarm at CSLI.
-   (3b) CSLI swarms with linguists.
-   (4a) She sprayed paint on the wall.
-   (4b) Mary sprayed the wall with paint.

Principle (c) suggests that (semantic) word sense distinctions should
only be made where they align with morpho-syntactic contrasts. For
example, WordNet distinguishes ten senses for the noun *bank*, but all
uniformly have the distribution of count nouns (although one might ask
whether there is a morpho-syntactic sub-division into relational vs.
non-relations senses). On the other hand, the count–mass distinction in
pairs like *much paper* (substance) vs. *many papers* (publication)
might seem indicative of a grammaticized sense distinction.

The current ERG makes comparatively few sense distinctions, often even
affording itself predicate polymorphism in argument positions that can
alternate between scopal and non-scopal values, for example:

-   (5a) I watched her arrival.
-   (5b) I watched her arrive.
-   (6a) I know the story.
-   (6b) I know that she left.
-   (7a) I believe the explanation.
-   (7b) I believe you.
-   (7c) I believe that you didn't cheat.
-   (7d) I believe in deep analysis.

Do we have strong intuitions about these? Can we articulate criteria
(operationalizable tests) for when to introduce (predicate-level) sense
distinctions? Closely related to these, we have scarcely attempted to
relate ERG predicates to external resources like VerbNet, FrameNet, or
WordNet. Of these, the latter seems least concerned with grammatical
contrasts, but what benefits could be obtained from spelling out such
relations?

-   (8a) She heard me attempt to sing.
-   (8b) She heard my attempt to sing.
-   (8c) She heard my attempt at singing.
-   (9a) \[I heard\] the choir perform the song.
-   (9b) \[I heard\] the performance of the song by the choir.
-   (9c) \[I heard\] the performance of the song.
-   (9d) \[I heard\] the performance of the choir.

—For the unlikely event that the discussion runs out of steam, also
consider:

-   \(10\) He was charged with public intoxication and resisting arrest.

<!-- -->

      (c / charge-05
       :ARG1 (h / he)
       :ARG2 (a / and
              :op1 (i / intoxicate-01
                    :ARG1 h
                    :location (p / public))
              :op2 (r / resist-01
                    :ARG0 h
                    :ARG1 (a2 / arrest-01
                           :ARG1 h))))
