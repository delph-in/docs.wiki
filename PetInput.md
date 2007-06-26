[TableOfContents](/TableOfContents)

# Overview

This page discusses available input formats to the PET parser cheap,
where the order of presentation is largely reflects historical order of
PET development, but also corresponds to increasing complexity (and,
thus, control of system behavior).

## Punctuation

punctuation-characters, found in grammar.set are ignored by PET (removed
from the input chart) for line-oriented input.

An example of the punctuation-characters found in pet/japanese.set.

    punctuation-characters := "\"!&'()*+,-−./;<=>?@[\]^_`{|}~。？…．，　○●◎＊".

Note that punctuation-characters are defined separately for the LKB (in
lkb/globals.lsp):

    (defparameter *punctuation-characters*
      (append
       '(#\space #\! #\" #\& #\' #\(
         #\) #\* #\+ #\, #\- #\. #\/ #\;
         #\< #\= #\> #\? #\@ #\[ #\\ #\] #\^
         #\_ #\` #\{ #\| #\} #\~)
       #+:ics
       '(#\ideographic_full_stop #\fullwidth_question_mark 
         #\horizontal_ellipsis #\fullwidth_full_stop
         #\fullwidth_exclamation_mark #\black_circle
         #\fullwidth_comma #\ideographic_space
         #\katakana_middle_dot #\white_circle)))

They are not removed from the other input modes (yy-mode,
pet-input-chart or MAF). They should be removed by the preprocessor that
creates the YY/PIC/MAF if they are not needed.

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

In this example, the words are shown on separate lines for clarity. In
the actual input, each line is a separate utterance, so **the words must
all be on the same line with a trailing carriage return at the end of
the utterance**.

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

where -yy or -tok=yy turns on the partial chart input mode, we virtually
always use packing nowadays, we want some verbosity of output, and we
enable the use of default lexical entries for unknown tokens.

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

## Guessing Unknown Word Lexical Types from the input POS

if you look at pet/english.set in the ERG distribution, you will find
some settings that determine the treatment of unknown words:

      posmapping :=
        UpperAndLowerCase $genericname
        UpperAndLowerCaseInitial $genericname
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

As of December 2006, the following lines need to be added to the
gen-lex.tdl file in the erg grammar and then compile the grammar again
(the generic\_mass\_count\_noun rule is missing):

      generic_mass_count_noun := n_-_mc-unk_le &
        [ STEM < *top* > ].

# Pet Input Chart (XML Input)

XML input mode is very similar to YY input mode. It allows you to
specify only simple tokens that get analysed internally by \\cheap or to
put all kinds of preprocessing information \\cheap can handle into the
input directly, namely POS, morphology, lexicon lookup and
multi-component entries.

It extends the YY mode in that it allows to have structured input tokens
to provide a means to encode, say, named entities resulting from base
tokens. It also allows to specify modifications to feature structures
(coming from lexicon entries.

It is called with -tok=xml\_counts and can be used in combination with
-default-les to trigger unknown words with POS tags, like in YY mode.

## Examples

A typical way of calling it, with xml input and the best ranked xml rmrs
output) would be:

    cat input.xml | cheap -tok=xml_counts -default-les -packing -mrs=xml -results=1 grammar.grm

A simple example input is given below:

    <?xml version="1.0" encoding="utf-8" standalone="no" ?>
    <!DOCTYPE pet-input-chart
     SYSTEM "/use/local/lib/xml/pic.dtd">
    <pet-input-chart>
    <!-- This FAQ is short -->
      <w id="W1" cstart="1" cend="5">
        <surface>This</surface>
        <pos tag="DD1" prio = "1.0" />
      </w>
      <w id="W2" cstart="7" cend="9">
        <surface>FAQ</surface>
        <pos tag="NP1 prio = "1.0" />
      </w>
       <w id="W2" cstart="7" cend="9" constant="yes">
        <surface>FAQ</surface>
        <typeinfo id="n_-_pn_le" baseform="no" prio="1.0">
          <stem>$genericname</stem>
          <fsmod path="SYNSEM.LKEYS.KEYREL.CARG" value="F.A.Q."/>
          </typeinfo>
      </w>
      <w id="W3" cstart="11" cend="12">
        <surface>is</surface>
        <pos tag="BE" prio = "1.0" />
      </w>
      <w id="W4" cstart="14" cend="18">
        <surface>short</surface>
        <pos tag="JJ" prio = "1.0" />
      </w>
     </pet-input-chart>

\[note: the two empty lines at the end of the input file appear
necessary when piping data into PET using the above command\]

The input is broken up into tokens &lt;w&gt;...&lt;/w&gt;, which must
have unique **id**s. Each token gives its start (cstart) and end (cend)
character position. It can also include a pos element, with the tag and
confidence (priority).

It also allows more detailed specifications (named entities, modified
feature structures, ...).

You can only enter a single pet-input-chart in a stream, and it must
start with the xml declaration and finish with at least two empty lines.
Alternatively, you can give the name of a file consisting of a single
pet-input-chart, or a list of such filenames, one on each line.

The example given below illustrates most of the available features.
Tokens **W0** and **W1** are not analysed at all by **cheap** because
the (boolean) **constant** attribute is **yes**.

-   The default value of this attribute is {\\tt no}, which means that

the token **W3** will be analysed by all of the activated preprocessing
modules in **cheap**.

    <?xml version="1.0" encoding="ISO-8859-1" standalone="no" ?>
    <!DOCTYPE pet-input-chart
      SYSTEM "/path/to/src/pet/doc/pic.dtd">
    <pet-input-chart>
      <w id="W0" cstart="1" cend="3" constant="yes">
        <surface>Kim</surface>
      </w>
      <w id="W1" cstart="5" cend="9" constant="yes">
        <surface>Novak</surface>
      </w>
      <ne id="NE0" prio="1.0">
        <ref id="W0">
        <ref id="W1">
        <pos tag="PN" prio="1.0">
        <typeinfo id="TNE0" baseform="no">
          <stem>$generic_name</stem>
          <fsmod path="SYNSEM.LOCAL.HEAD.FORM" value="Kim Novak"/>
        </typeinfo>
      </ne>
      <w id="W2" cstart="11" cend="16" constant="yes">
        <surface>sleeps</surface>
        <pos tag="VVFIN" prio="7.80000e-1"/>
        <pos tag="NN" prio="2.30000e-2"/>
        <typeinfo id="W1A1">
          <stem>sleep</stem>
          <infl name="$third_sg_fin_verb_infl_rule"/>
        </typeinfo>
        <typeinfo id="W1A2">
          <stem>sleep</stem>
          <infl name="$plur_noun_infl_rule"/>
        </typeinfo>
      </w>
      <w id="W3" cstart="18" cend="22">
        <surface>badly</surface>
        <pos tag="ADV" prio="1.00000e+1"/>
      </w>
    </pet-input-chart>

Token **NE0** is an example of a complex token referencing a sequence of
two base tokens. Its **typeinfo** directly gives the HPSG type name
whose feature structure should be used as lexical item in **cheap**.
While in YY mode this was triggered by a leading special character, in
XML the attribute **baseform** decides if the string enclosed by the
**&lt;stem&gt;** tag is to be interpreted as lexical base form or as
type name. The default value of **baseform** is **yes**. In this token,
the surface string is unified into the feature structure under path
**SYNSEM.LOCAL.HEAD.FORM**, which is specified with the
**&lt;fsmod&gt;** tag. The value of an **&lt;fsmod&gt;** may be an
arbitrary string. **cheap** will add a dynamic symbol if the string is
not a known type or symbol name.

Every **&lt;typeinfo&gt;** tag potentially generates a lexical item (if
it leads to a valid lexical feature structure). Thus, there will be two
readings for the token **W2** (*sleeps*), whereas internal analysis of
the surface form has been inhibited. This need not be necessarily so. It
is possible to provide external analyses and have a **&lt;w&gt;** token
also being analysed internally if the **constant** flag is omitted or
set to **no**.

The XML tag **&lt;surface&gt;** encloses the surface string,
**&lt;pos&gt;** and **&lt;path&gt;** tags are analogous to YY mode;
multiple **&lt;infl&gt;** rules in a **&lt;typeinfo&gt;** will have to
be considered from first to last.

XML input mode can be used in two different ways, either by specifying a
file name containing the XML data (preferably with correct XML header
and DTD or DTD URL specification) or by giving the XML data directly.

If the XML data is put directly into the standard input, it *must* start
with a valid XML header **&lt;?xml version="1.0" ... ?&gt;** with no
leading whitespace, because recognition of the header triggers the
reading of XML from standard input. The end of the data is marked by an
empty line (two consecutive newline characters), therefore, the data
itself, including an eventually given DTD, may not contain empty lines.

## PIC (pet-input-chart) DTD

This is the pic.dtd from the \[wiki:[HeartofgoldTop](HeartofgoldTop)
Heart of Gold\].

    <!ELEMENT pet-input-chart ( w | ne )* >
      <!-- base input token -->
      <!ELEMENT w ( surface, path*, pos*, typeinfo* ) >
      <!ATTLIST w         id ID      #REQUIRED
                      cstart NMTOKEN #REQUIRED
                        cend NMTOKEN #REQUIRED
                        prio CDATA   #IMPLIED
                    constant (yes | no) "no" >
      <!-- constant "yes" means: do not analyse, i.e., if the tag contains
           no typeinfo, no lexical item will be build by the token -->
     
      <!-- The surface string -->
      <!ELEMENT surface ( #PCDATA ) >

      <!-- numbers that encode valid paths through the input graph (optional) -->
      <!ELEMENT path EMPTY >
      <!ATTLIST path     num NMTOKEN #REQUIRED >
     
      <!-- every typeinfo generates a lexical token -->
      <!ELEMENT typeinfo ( stem, infl*, fsmod* ) >
      <!ATTLIST typeinfo   id ID     #REQUIRED
                         prio CDATA  #IMPLIED
                     baseform (yes | no) "yes" >
      <!-- Baseform yes: lexical base form; no: type name -->

      <!-- lexical base form or type name -->
      <!ELEMENT stem ( #PCDATA ) >

      <!-- type name of an inflection rule-->
      <!ELEMENT infl  EMPTY >
      <!ATTLIST infl    name CDATA   #REQUIRED >

      <!-- put type value under path into the lexical feature structure -->
      <!ELEMENT fsmod  EMPTY >
      <!ATTLIST fsmod   path CDATA   #REQUIRED
                       value CDATA   #REQUIRED >

      <!-- part-of-speech tags with priorities -->
      <!ELEMENT pos  EMPTY >
      <!ATTLIST pos      tag CDATA   #REQUIRED
                        prio CDATA   #IMPLIED >

      <!-- structured input items, mostly to encode named entities -->
      <!ELEMENT ne  ( ref+, pos*, typeinfo+ )  >
      <!ATTLIST ne        id ID      #REQUIRED
                        prio CDATA   #IMPLIED >
     
      <!-- reference to a base token -->
      <!ELEMENT ref  EMPTY >
      <!ATTLIST ref      dtr IDREF   #REQUIRED >

## Encoding issues

By default the XML parser used with cheap (libxerces) can handle
iso-8859-1 and utf-8. To get other encodings, such as euc-jp, you need
to link the xml parser against the icu libraries.

For **debian** and derivatives this means:

    apt-get install sudo apt-get install libxercesicu25 icu

rather than:

    apt-get install sudo apt-get install libxerces25 

# SMAF

See [SmafTop](SmafTop).
