# Overview

This page discusses available input formats to the PET parser cheap,
where the order of presentation is largely reflects historical order of
PET development, but also corresponds to increasing complexity (and,
thus, control of system behavior).

# Line-Oriented Input

# YY Input Mode

YY (activated by the -yy option) input mode facilities parsing from a
partial (lexical) chart, i.e. it assumes that tokenization (and other
text-level pre-processing) have been performed outside of cheap. YY
input mode facilitates token-level ambiguity, multi-word tokens, some
control over what PET should do for morphological analysis, the use of
POS tags on input tokens to enable (better) unknown word handling, and
generally feeding a word graph (as, for example, obtained from a speech
recognizer) into the parser.

There are at least three existing descriptions of YY input mode that we
should merge into one for this page. Here is mine (oe, 06/10/04).

let me introduce the format that we mentioned yesterday by example:

      (42, 0, 1, 1, "This" "This", 0, "null", "DD1" 1.00)
      (43, 1, 2, 1, "FAQ" "FAQ", 0, "null", "NP1" 1.00)
      (44, 2, 3, 1, "will" "will", 0, "null", "VM" 1.00)
      (45, 3, 4, 1, "concentrate" "concentrate", 0, "null", "VV0" 1.00)
      (46, 4, 5, 1, "on" "on", 0, "null", "II" 1.00)
      (47, 5, 6, 1, "the" "the", 0, "null", "AT" 1.00)
      (48, 6, 7, 1, "wireless" "wireless", 0, "null", "JJ" 1.00)
      (49, 7, 8, 1, "systems" "systems", 0, "null", "NN2" 1.00)
      (50, 8, 9, 1, "used" "used", 0, "null", "VVN" 1.00)
      (51, 9, 10, 1, "in" "in", 0, "null", "II" 1.00)
      (52, 10, 11, 1, "the" "the", 0, "null", "AT" 1.00)
      (53, 11, 12, 1, "United" "United", 0, "null", "JJ" 1.00)
      (54, 12, 13, 1, "States" "States", 0, "null", "NN2" 1.00)
      (55, 13, 14, 1, "." ".", 0, "null", "." 1.00)

all of this i can feed into PET as follows

      cheap -yy -packing -verbose=4 -default-les english.grm

where -yy turns on the partial chart input mode, we virtually always use
packing nowadays, we want some verbosity of output, and we enable the
use of default lexical entries for unknown tokens.

each token in the above example has the following format:

-   (*id*, *start*, *end*, *path*<sup>+</sup>, *form* *surface*, *ipos*,
    *irule*<sup>+</sup>, {*pos* *p*}<sup>+</sup>)

i.e. each token has a unique identifier and start and end vertex. we
will ignore the *path* component for our purposes (membership in one or
more paths through a word lattice). form is what we use for lexical
look-up (surface provides the original surface form in case there was
some normalization already, e.g. "EmailErsatz" "oe@yy.com"). we will
ignore *ipos* and *irule*, in turn, since we leave morphological
analysis to PET. the rest is a sequence of tag plus probability pairs.
we used to include the probabilities in parse ranking; these days they
are plain ignored. it is legitimate to have multiple tokens for a
position, or tokens spanning multiple positions.

if you look at pet/english.set in the ERG distribution, you will find
some settings that determine the treatment of unknown words:

      posmapping :=
        UpperAndLowerCase $genericname
        UpperAndLowerCaseInitial $genericname
      #|
        JJ $generic_adj
        JJR $generic_adj_compar
        JJS $generic_adj_superl
        NN $generic_sg_noun
        NN $generic_mass_noun
        NNS $generic_pl_noun
        NNPS $generic_pl_noun
        NNP $genericname
        FW $generic_mass_noun
        RB $generic_adverb
        VB $generic_trans_verb_bse
        VBD $generic_trans_verb_past
        VBG $generic_trans_verb_prp
        VBN $generic_trans_verb_psp
        VBP $generic_trans_verb_presn3sg
        VBZ $generic_trans_verb_pres3sg
      |#
        JJ $generic_adj
        JA $generic_adj
        JB $generic_adj
        JBR $generic_adj_compar
        JBT $generic_adj_superl
        JJT $generic_adj_superl
        NN $generic_mass_noun
        NN1 $generic_sg_noun
        NN2 $generic_pl_noun
        NP1 $genericname
        NP2 $genericname
        NNSB $generic_title_noun
        NNSB1 $generic_title_noun
        NNSB2 $generic_title_noun
        RR $generic_adverb
        VV0 $generic_trans_verb_bse
        VV0 $generic_trans_verb_presn3sg
        VVD $generic_trans_verb_past
        VVD $generic_trans_verb_psp
        VVN $generic_trans_verb_psp
        VVN $generic_trans_verb_past
        VVG $generic_trans_verb_prp
        VVZ $generic_trans_verb_pres3sg
      .

which determines what happens for unknown words, i.e. tokens whose form
is not found in the native lexicon. the top part of the mapping (which
is commented out in the current release version) is for PTB tags, the
lower part for CLAWS tags.

i suspect both the mapping and constraints on generic entries will need
some fine-tuning. consider our initial example: FAQ is not in the ERG
lexicon. RASP (wrongly, i think) tags it as a proper noun, thus we use
the $genericname lexical entry. when dan did these generic entries, we
did not have a tagger (i.e. always threw in all of them), hence he made
these entries fairly constrained with respect to their combinatorics: in
this case, $genericname does not allow combination with a specifier,
hence the above still fails to parse. changing its tag to NN or NN1 we
get nine readings, the first of which looks plausible.

# XML Input
