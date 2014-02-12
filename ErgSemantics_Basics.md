# Terminology

ERG meaning representations are couched in Minimal Recursion Semantics
(MRS) and formally are triples 〈*T*, *R*, *C*〉, with *T* being the
(global) *top handle*, *R* a set of *elementary predications*, and *C* a
set of *handle constraints*.

Each elementary predication (EP) is comprised of a *predicate* (an
identifier of the relation) and a set of *role*–*argument* pairs, where
the roles draw from a small, fixed inventory of role lables
(ARG<sub>0</sub>, ..., ARG<sub>n</sub> for ‘regular’ arguments; RSTR and
BODY on generalized quantifiers; and a few others in more specialized
constructions). Role values (i.e. arguments) are variables. Predicates
can be optionally parameterized by a constant argument, and these
parameters are at times noted as a CARG pseudo-role.

There are three types of variables in MRS, *eventualities* (of type
*e<sub>i</sub>*), instances (of type *x<sub>j</sub>*) and labels or
handles (of type *h<sub>k</sub>*). Of these, the latter serve a
formalism-internal role (i.e. assuming a suitable variant of predicate
logic as the object language, MRS handles do not map onto logical
variables. Eventualities and instances, on the other hand,
prototypically correspond to the semantics of verbal and nominal
expressions, respectively; they can be ‘refined’ with what we call
*variable properties*, e.g. TENSE or SF (sentence force) on
eventualities, and NUM(ber) or PERS(on) on instances. Variable
properties range over a fixed inventory of possible values, organized in
a multiple-inheritance hierarchy to allow underspecification.

Finally, *handle constraints* are an element of the MRS mechanics of
scope underspecification, expressing a binary relation between two
handles. The ERG limits itself to only one type of handle constraints,
called ‘qeq’ (or =q), representing handle equality modulo quantifier
insertion.

# Intrinsic Arguments

In the ERG, all elementary predications have an ARG0 role, providing the
*intrinsic argument* of a relation, e.g. the instance variable
introduced by the semantics of a nominal expression, or the eventuality
corresponding to the semantics of a verbal expression in a
(Neo-)Davidsonian representation. This intrinsic argument is at times
also refered to as the *distinguished variable* (Oepen & Lønning, 2006)
or *characteristic variable* (Copestake 2009).

For what is quite likely a blend of linguistic and technical reasons,
the ERG also introduces intrinstic variables in the semantics of, among
others, adjectives, adverbs, and prepositions–eventualities in all three
cases.

# Parameterized Relations

# Non-Scopal Arguments

# Scopal Arguments

# Quantification

All quantifiers qeq the label of their bound variable's EP (ARG0) as
their RSTR.

    h0:_[ ARG0 x ]
    _[ ARG0 x, RSTR h1 ]
    { h1 =q h0 }

# Intersective Modification

# Logical Conjunction

# Scopal Operators

# Different Types of Predicates

# More Information

-   [ErgSemantics](ErgSemantics) main page

-   [Inventory](ErgSemantics_Inventory) of semantic phenomena (to be)
    documented

-   [How to cite this work](ErgSemantics_HowToCite)
