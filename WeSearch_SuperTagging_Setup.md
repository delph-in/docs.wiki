# Instructions

Supertagging in this manner requires chartmapping.

## Extracting supertags for training (and train TnT)

I have code that will extract lexical types (and optionally inflectional
rules) from a derivation tree in a profile, and align these tags with
the input lexical items (ie post-REPP). This depends on having a
grammar/profile with the p-input relation containing the input tokens,
and the token feature structures in the derivation tree. This code
requires a grammar file and a profile, and produces output that can be
used to train TnT (although other output formats are possible).

Download the extraction code:

    svn co http://svn.delph-in.net/mu/preprocess/STAG/branches/input/ 

Compile it:

    autoreconf -i 
    ./configure 
    make 

Run:

    ./tagextract [-i] $LOGONROOT/lingo/erg/english.tdl $LOGONROOT/lingo/erg/tsdb/gold/wescience > wescience.tags

Train:

    $LOGONROOT/coli/bin/linux.x86.32/tnt-para -o ws_model wescience.tags

## Changing the grammar

There are three types of changes need to be made to the grammar to use
supertags for restriction:

### Settings

To use the inbuilt tagging capabilities of PET (which will be rolled
into trunk once there has been wider testing, and agreement from
grammarians to release the grammars with the appropriate settings file),
certain settings need to be set in the pet dir of the grammar:

*taggers*: most important, lists the taggers in order they are to be
run. The actual string used to indicate individual taggers is not
important, as long as the relevant settings (below) are prefixed with
the same string.

-   &lt;prefix&gt;*-command*: REQ, command line for tagger

-   &lt;prefix&gt;*-tok\_sep*: REQ, string that separates tokens

-   &lt;prefix&gt;*-utt\_sep*: REQ, string that separates items

-   &lt;prefix&gt;*-tag\_format*: REQ, specifies the output of the
    tagger, one of:

    -   "single" - one tag per token, format: word tag
    -   "multi" - multiple tags per token, format: word (tag prob)+
    -   "genia" - genia output, format: word lemma POS chunk NE

-   &lt;prefix&gt;*-arguments*: OPT, command line arguments for tagger

-   &lt;prefix&gt;*-mapping*: OPT, words that should be mapped before
    input to tagger

-   &lt;prefix&gt;*-utterance-start*: OPT, token that should be given to
    tagger before each item (for taggers that assume continuous input)

-   &lt;prefix&gt;*-utterance-end*: OPT, token that should be given to
    tagger after each item (for taggers that assume continuous input)

-   &lt;prefix&gt;*-pos\_sep*: OPT, string to separate token and POS in
    tagger input. Non-empty pos\_sep indicates that the tagger expects
    token and POS as input.

-   &lt;prefix&gt;*-namedentities*: OPT, controls whether named entities
    are added as extra tokens. Ignored if tag\_format != "genia".

### TDL type changes

An STAG feature and stag type needs to be added to the grammar. If the
supertags are to include inflectional rules, there also needs to to be a
feature to pass around a lexical rule list to be discharged. The
supertagger-types.tdl file available at:
<http://svn.delph-in.net/mu/preprocess/STAG/branches/input/stag_utils/supertagger-types.tdl>
makes the edits to the current ERG (via type addendum where
appropriate).

### Token mapping rules

## Running the parser

Currently, a branch of PET has the ability to tag with both POS tags and
supertags built in. To use, check out and compile the code:

    svn co https://pet.opendfki.de/repos/pet/branches/tagger

    autoreconf -i
    ./configure --with-tsdb=$LOGONROOT/lingo/lkb
    make

Run cheap with a -tagger option that selects the settings file (above)
with the right set of taggers.
