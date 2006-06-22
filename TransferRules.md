This page describes the transfer rules used for, among other things,
\[wiki:[MachineTranslationTop](MachineTranslationTop) MT\] and
\[wiki:[JacyGeneration](JacyGeneration) Generation\].

# Transfer Rules

A transfer rule is a quadruple &lt;F, C, I, O&gt;, where each element is
a partial MRS, with:

-   \- F: an input filter; when F matches against the input MRS, the
    rule is
    -   blocked; F is evaluated **after** C and I have matched;

    \- C: the input context; needs to match for a rule to apply and
    binds
    -   variables, but is preserved in the output;

    \- I: the input description; matches against the input MRS;
    everything that
    -   was matched in the input will be replaced by the OUTPUT part;

    \- O: the output description; everything in the OUTPUT part is
    inserting
    -   into the MRS, respecting variable bindings that have been
        established in matching earlier components.

There is also a mysterious fifth element FLAGS, which has three subtypes
(OPTIONAL, EQUAL, SUBSUME).

An example transfer rule (from [JaEn](/JaEn)):

This takes an input ep with a predicate of "\_inu\_n\_rel" (犬) and
transfers it to one with a predicate of "\_dog\_n\_1\_rel" (*dog*),
preserving the values of the LBL and ARG0.

    inu_n := noun_mtr &
    [ INPUT.RELS < [ PRED "_inu_n_rel" ] >,
      OUTPUT.RELS < [ PRED "_dog_n_1_rel" ] > ].

which is a subtype of:

    noun_mtr := monotonic_mtr &
    [ INPUT.RELS < [ LBL #h1, ARG0 #x1 ] >,
      OUTPUT.RELS < [ LBL #h1, ARG0 #x1 ] > ].

## Regular Expressions

You can use regular expressions in predicate names, by starting them
with a tilde **\~**. They cannot be used with variables. Regular
expressions are commonly used in the CONTEXT element, both for transfer
and generation.

Here is an example of a pair of rules to switch the arguments of
prepositions. The first rule identifies prepositions using a regular
expression \~\_p\_ and marks them with a special predicate. The second
rule removes the special predicate, and reverses the arguments.

    prep_mark_jf := monotonic_mtr &
    [ CONTEXT.RELS < [ PRED "~_p_", LBL #h0, ARG0 #e1 & e ] >,
      FILTER.RELS < [ PRED "prep_swap_mark", LBL #h0, ARG0 #e1 ] >,
      OUTPUT.RELS < [ PRED "prep_swap_mark", LBL #h0, ARG0 #e1 ] >,
      FLAGS.EQUAL < #e1 > ].

    prep_swap_jf := monotonic_mtr &
    [ INPUT.RELS < [ LBL #h1, PRED #pred, 
                     ARG0 #e1, ARG1 #1, ARG2 #2 ],
                   [ PRED "prep_swap_mark", LBL #h1, ARG0 #e1 ] >,
      OUTPUT.RELS < [ LBL #h1, PRED #pred, 
                      ARG0 #e1, ARG1 #2, ARG2 #1 ] > ].

A filter makes sure no special predicates remain:

    mark_ditch_cf := elision_mtr &
    [ INPUT.RELS < [ PRED "~_mark$" ] > ].

# Interlingua

In MT, if you choose predicate names and definitions wisely, you can
transfer some things without the need for rules. To do this, you list
the predicates in **\*transfer-interlingua-predicates\***.

-   In lkb/mt.lisp:

<!-- -->

    (defparameter *transfer-interlingua-predicates*
      '(lkb::named_rel lkb::proposition_m_rel))
