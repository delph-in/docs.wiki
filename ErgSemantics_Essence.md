# ERS: High-Level Characterization

In a nutshell, English Resource Semantics (ERS; see
[ErgSemantics](ErgSemantics)) captures *sentence meaning* in an
underspecified representation that is compatible with logic-based
approaches to natural language semantics.

# Predicate–Argument Structure

      Kim gave Sandy a book.
      Kim gave a book to Sandy.
      Sandy was given a book by Kim.
      A book was given to Sandy by Kim.

      This technique is impossible to apply.
      It is impossible to apply this technique.
      [To apply this technique is impossible.]
      [Applying this technique is impossible.]

      The barking dog arrived.
      The dog that was barking arrived.
      The dog barking [in the basement] arrived.

# Quantification and Scope

ERS provides partially-specified information about the scope of
quantifiers (and scopal operators, see below). Our representation is
underspecified in the sense that we give just one ERS for:

    Every dog chases a cat.

even though there are two readings, depending on the relative scope of
the quantifiers:

    ∀x dog(x) ∃y cat(y) chase (x,y)
    ∃y cat(y) ∀x dog(x) chase (x,y)

Nonetheless our representations do give partial information about scope,
in keeping with the facts of English. There are two primary ways in
which English syntax puts hard constraints on quantifier scope. The
first is that the restriction of a quantifier must include the rest of
the (non-quantificational) material in the noun phrase. This is why the
two following sentences are not true in all the same situations:

    All funny jokes are short.
    All short jokes are funny.

This difference is captured in the ERS by constraining the restriction
(second argument) of each quantifier, as can be seen in our
representations for these two examples. The quantifier expressed by
*all*, when viewed as a generalized quantifier, expresses a subset
relation: For sentences with *all* to be true, the set described by its
restriction must be a subset of the set described by its body. The
handles and associated handle constraints shown in red in these ERSs
relate the restriction argument of *all* to the appropriate elementary
predications.

<img src="http://faculty.washington.edu/ebender/funnyshort.jpg" title="http://faculty.washington.edu/ebender/funnyshort.jpg" class="external_image" alt="http://faculty.washington.edu/ebender/funnyshort.jpg" />
<img src="http://faculty.washington.edu/ebender/shortfunny.jpg" title="http://faculty.washington.edu/ebender/shortfunny.jpg" class="external_image" alt="http://faculty.washington.edu/ebender/shortfunny.jpg" />

# Negation, Modality, Operators

# Sense Distinctions and Argument Identification

# Composition and Sentence Meaning

## Gloating with pride

-   Predicate-argument structure
    -   Distinguishing between expletive and 'real' pronouns
-   Scope
-   Negation, modality (and other scopal operators)
-   Grammaticized sense distinctions
-   Tense, aspect

## Something to offer

-   Names
-   Information structure

## Some embarassment

-   Event types/Akionsart
-   Presupposition
-   Discourse status
-   Politeness

# Below the level of composition

-   Fine-grained word sense distinctions
-   Named entity types

# Never grammatically disambiguated

-   Distributive v. collective readings of coordination
-   Scope islands
-   Event quantification

# Further computation being done

-   Quantifier scope resolution
-   Coreference resolution

# Discourse processing

-   Presupposition projection
-   Coherence relations/rhetorical structure
-   Discourse moves/adjacency pairs
