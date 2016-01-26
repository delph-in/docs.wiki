# Terminology

ERG meaning representations are couched in Minimal Recursion Semantics
(MRS; Copestake et al 2005), which in turn is conceptualized as a
metalanguage for describing logical forms in some suitable object
language. Formally, the meaning representations are triples 〈*T*, *R*,
*C*〉, with *T* being the (global) *top handle*, *R* a set of
*elementary predications*, and *C* a set of *handle constraints*.

Each elementary predication (EP) is comprised of a *predicate symbol*
(henceforth simply *predicate*; an identifier of the predication) and a
set of *role*–*argument* pairs, where the roles draw from a small, fixed
inventory of role labels (ARG<sub>0</sub>, ..., ARG<sub>n</sub> for
‘regular’ arguments; RSTR and BODY on generalized quantifiers; and a few
others in more specialized constructions). Role values (i.e. arguments)
are variables. Predicates can be optionally parameterized by one or more
constant arguments.

Finally, *handle constraints* are an element of the MRS mechanics of
scope underspecification, expressing a binary relation between two
labels. The ERG limits itself to only one type of handle constraint,
called ‘qeq’ (or =q), representing label equality modulo quantifier
insertion.

# Variable Types

There are three types of variables in MRS, *event(ualitie)s* (of type
*e*), *instances* (of type *x*) and *labels* or *handles* (of type *h*).
Of these, the latter serve a formalism-internal role, i.e. assuming a
suitable variant of predicate logic as the object language, MRS labels
do not map onto logical variables. Eventualities and instances, on the
other hand, prototypically correspond to verbal and nominal expressions,
respectively. In addition to these most specific variable types, there
are underspecifications as follows: *i* (called *individual*) is a
supertype of eventualities and instances; *p* (the half-way mark in the
alphabet between *h* and *x*) is a supertype of labels and instances;
and *u* (for unspecific or maybe unbound) is a supertype of all of the
above. Note that Copestake et al (2001) use the term *individual* where
we use *instance*. As there is no previously established term for the
abstraction over *e* and *x*, we have reclaimed *individual* for that
purpose.

Non-label variables can be ‘refined’ with what we call *variable
properties*, e.g. TENSE or SF (sentence force) on eventualities, and
NUM(ber) or PERS(on) on instances. Variable properties range over a
fixed inventory of possible values, organized in a multiple-inheritance
hierarchy to allow underspecification.

# Intrinsic Arguments

In the ERG, all elementary predications have an ARG0 role, providing the
*intrinsic argument* of a relation, e.g. the instance variable
corresponding to a nominal expression, or the eventuality corresponding
to a verbal expression in a (Neo-)Davidsonian representation. This
intrinsic argument is at times also referred to as the *distinguished
variable* (Oepen & Lønning, 2006) or *characteristic variable*
(Copestake 2009). We will at times say that a predication ‘introduces’
its intrinsic argument.

For what is quite likely a blend of linguistic and technical reasons,
the ERG also introduces intrinsic variables in the semantics of, among
others, adjectives, adverbs, and prepositions–eventualities in all three
cases (see the [ErgSemantics Design page](/ErgSemantics/Design#adjadv)).

# Surface v. Abstract Predicates (and Naming Conventions)

ERS predications are comprised of a predicate symbol and a set of
labeled arguments, e.g. something like

      h:_see_v_1[ARG0 e, ARG1 x1, ARG2 x2]

The predicate symbols can be divided into two classes: *surface*
predicates and *abstract* predicates. (Related terminology, with subtle
variation in definitions, that has been used in the context of MRS and
DELPH-IN grammars throughout the years include *real* and *grammar*, as
well as *object-level* and *meta-level* predicate, for *surface* and
*abstract* predicates, respectively.)

Surface predicates follow a naming convention where the symbol is
composed of three components, called *lemma*, *pos*, and *sense*, and
the *pos* field (despite its morpho-syntactic name) serves to make
top-level semantic sense distinctions that mostly align with a coarse
inventory of word classes, e.g. ‘v’(erbal), ‘n’(ominal),
‘p’(repositional), or ‘q’(uantificational). Surface predicates, by
convention, are marked by a leading underscore (‘\_’; U+005F); as the
*sense* field is optional, this means that surface predicates will
contain between two and three underscores, including the initial one.
Surface predicates all have corresponding lexical entries whose
orthography is a (possibly inflected) form of the lemma field in the
predicate. Conversely, the vast majority of lexical entries introduce
surface predicates.

Abstract predicates, on the other hand, constitute a smaller class. They
are used to represent the semantic contribution of grammatical
constructions or more specialized lexical entries (such as the
comparative use of *more*). By convention abstract predicates much start
with a character other than the underscore (but may include any number
of underscores).

Predicate symbols (surface or abstract) are *not* case-sensitive and by
convention typically rendered in all lowercase letters.

# Parameterized Relations

To avoid proliferation of predicates, some relations are parameterized,
i.e. include a parameter (which technically is distinct from the
arguments of the predication and typically will correspond to a constant
in an object-language logic). Parameters are represented as
case-sensitive strings. In the ERG at least, no relation takes more than
one parameter.

For example, proper names are represented as follows in the
[''fingerprint'' language](/ErgSemantics#fingerprints):

      named(Abrams)[ARG0 x]

In the so-called [''simple'' MRS serialization](MrsRfc) (which is *not*
the fingerprint language), parameters are interspersed with regular
arguments, using the pseudo-role label CARG:

      named[ARG0 x, CARG "Abrams"]

# Terminology of Convenience

In describing the analyses in ERS, we sometimes find a need to refer to
MRS fragments, i.e. interconnected groups of predications that don't
necessarily constitute the full ERS for an item. In doing so, we wish to
differentiate between groups of predications centered on an EP with an
intrinsic variable of type *e* and those centered on an EP with an
intrinsic variable of type *x*. As an informal terminology of
convenience, we introduce the terms *situation* and *group* for these
respectively. Semi-formally, a situation on this view includes (a) the
‘main’ predication (typically contributed by a verb, but in other cases
by an adjective, preposition, etc.); (b) the full semantics of all its
arguments; and (c) the full semantics of all its non-scopal modifiers.
For example, in the semantic representation associated with *Kim
believes that Sandy probably left early.*, the situation centered on the
EP contributed by *believes* would include the entire ERS, that centered
on the EP from *probably* the semantic contribution of *probably*,
*left*, *early* and *Sandy*, and that centered on the EP from *left*
only the semantic contribution of *left*, *early* and *Sandy*.
Similarly, in the ERS for *He was a loving husband.* we can identify a
situation centered on the EP contributed by *loving* which includes the
contributions of *loving*, *husband* and *a*.

Nearly analogously, and still semi-formally, a *group* includes (a) the
‘main’ predication (here typically contributed by a noun); (b) the full
semantics of any modifiers of the noun (including complex ones, like
relative clauses); (c) the quantifier predication which ‘binds’ the
intrinsic variable of the ‘main’ predication; (d) the full semantics any
arguments of the ‘main’ predication, in case of relational nouns. For
example, in *The dog that barked at that car slept.*, the group centered
on *dog* includes the full ERS with the exception of the semantic
contribution of *slept*, while the group centered on *car* includes only
the semantic contribution of *car* and *that*.

We will call an *operator* any predication that takes at least one
scopal (i.e. label-valued) argument, e.g. negation, scopal adverbs like
*probably*, modal operators like *must*, and the relations introduced by
verbs like *doubt*. The scopal arguments of operators are always
situations (in the current ERG), and the operator together with its
argument(s) denotes a new (complex) situation.

# Non-Scopal Arguments

Beyond its intrinsic argument, a predication can take additional
arguments, for example to encode the two ‘participants’ in the two-place
‘eating’ relation corresponding to an utterance like *The girl ate an
apple.* Here, the two nominal arguments will each introduce a quantified
instance variable, call them x<sub>1</sub> and x<sub>2</sub>, which will
be bound to the ARG1 and ARG2 roles in the predication introduced by
*eat*. Non-label arguments (i.e. variables of types *x* or *e*, as well
as of their underspecified supertype *i*) are called *non-scopal*, i.e.
such variable bindings do not correspond to subordination (or a
dominance relation) in the scope tree.

# Scopal Arguments

Arguments to predications that are of type *h* (i.e. a label) are called
scopal arguments. These appear across a range of predication types,
including quantifier predications which have scopal arguments for both
the restriction (RSTR) and body (BODY) positions, verbs such as
*believe* or *ask* which can embed clauses, other one- or two-place
scopal operators such as *not*, *probably*, *before*, *because*, etc.

# Quantification

The ERG assumes that all instance variables (of type *x*) are bound by a
generalized quantifier, i.e. a predication whose ARG0 (or BV in some
derived MRS views) is the instance variable, and whose restriction
(RSTR) is the predication that has the variable as its intrinsic
argument. As Copestake et al (2005) argue, the syntax of English leaves
the restriction and body of quantifiers largely underconstrained. The
exception to this is the constraint that the semantic contribution of
the nominal constituent that a determiner
(quantifier-predicate-introducing element) attaches to in the syntax is
required to be within the restriction of the quantifier, so that for
example *All white cats are deaf* does not mean the same thing as *All
deaf cats are white*. Nonetheless, even within the RSTR value of
quantifiers there is still some underspecification, as illustrated by
the example *Every nephew of some politician ran*, where the semantic
contribution of *politician* is necessarily in the restriction of both
*every* and *some*, but those two can be interpreted with either scoping
order. Thus in the ERG, the BODY of quantifier predications is left
unconstrained, while the RSTR is linked to the semantic contribution of
the N-bar, via a qeq cosntraint:

      h0:*[ ARG0 x ]
      [ ARG0 x, RSTR h1 ]
      { h1 =q h0 }

# Non-Scopal Modification

Among non-scopal argument relations there is a distinguished class where
the argument-taking predication shares its label (i.e. position it the
scope tree) with the predication that introduces the argument as its
intrinsic argument. For example, the ERS for *Every white cat is deaf*
includes the sub-structure

      h0:_cat_n[ARG0 x1]
      h0:_white_a[ARG0 e2, ARG1 x1]

where x1 is the intrinsic argument of \_cat\_n and the ARG1 of
\_white\_a, and \_cat\_n and \_white\_a share their labels. This type of
configuration and its role in our analyses are described further on the
[ErgSemantics Design page](/ErgSemantics/Design#NonScopalModification).

We note here that scopal operators, whether introduced as heads or
modifiers in the syntax are indistinguishable in the semantics, and so
from a semantic representation point of view, there is no such thing as
a scopal modifier.

# Logical Conjunction

# More Information

-   [ErgSemantics](ErgSemantics) main page

-   [Inventory](ErgSemantics_Inventory) of semantic phenomena (to be)
    documented

-   [How to cite this work](ErgSemantics_HowToCite)

# References

Copestake, A., Flickinger, D., Pollard, C., & Sag, I. A. (2005). Minimal
recursion semantics: An introduction. Research on Language and
Computation, 3(2-3), 281-332.

Copestake, A., Lascarides, A., & Flickinger, D. (2001, July). An algebra
for semantic construction in constraint-based grammars. In Proceedings
of the 39th Annual Meeting on Association for Computational Linguistics
(pp. 140-147). Association for Computational Linguistics.
