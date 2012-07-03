# Instructions

## Extracting supertags for training (and train TnT)

I have code that will extract lexical types (and optionally inflectional
rules) from a derivation tree in a profile, and align these tags with
the input lexical items (ie post-REPP). This depends on having a
grammar/profile with the p-input relation containing the input tokens,
and the token feature structures in the derivation tree. This code
requires a grammar file and a profile, and produces output that can be
used to train TnT (although other output formats are possible).

Download the extraction code:

{{{svn co <http://svn.delph-in.net/mu/preprocess/STAG/branches/input/>

Compile it:

{{{autoreconf -i ./configure make}}}

Run:

./tagextract \[-i\] $LOGONROOT/lingo/erg/english.tdl $LOGONROOT/lingo/erg/tsdb/gold/wescience &gt; wescience.tags

Train:

$LOGONROOT/coli/bin/linux.x86.32/tnt-para -o ws\_model wescience.tags

## Changing the grammar

## Running the parser
