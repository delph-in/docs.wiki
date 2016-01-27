# Request For Comments: MRS

## Overview

Minimal Recursion Semantics (MRS; see Copestake et al., 2005) is a
framework for computational semantics characterised by a flat structure
(hence the "minimal recursion"). It allows for underspecification, so
true scopal ambiguities can be left ambiguous, or fully specified if
needed. This RFC aims to be a reference document for developers writing
code to process MRSs. See below for the [formal
properties](/MrsRfc#FormalProperties) of MRS objects. For ways to
represent MRS objects textually, see the [serialization
formats](/MrsRfc#SerializationFormats) section.

Unless otherwise noted, most information below is adapted from Copestake
et al. (2005). The reader is referred to this paper for more information
on the theory of MRS.

Here is an example in the Simple-MRS serialization of the sentence "The
road rises from there."

```
   1 [ LTOP: h1
   2   INDEX: e2 [ e SF: PROP TENSE: PRES MOOD: INDICATIVE PROG: - PERF: - ]
   3   RELS: < [ _the_q_rel<0:3> LBL: h3 ARG0: x5 [ x PERS: 3 NUM: SG IND: + ] RSTR: h6 BODY: h4 ]
   4           [ "_road_n_1_rel"<4:8> LBL: h7 ARG0: x5 ]
   5           [ "_rise_v_1_rel"<9:14> LBL: h8 ARG0: e2 ARG1: x5 ]
   6           [ _from_p_dir_rel<15:19> LBL: h8 ARG0: e9 [ e SF: PROP TENSE: UNTENSED MOOD: INDICATIVE PROG: - PERF: - ] ARG1: e2 ARG2: x10 [ x PERS: 3 NUM: SG ] ]
   7           [ place_n_rel<20:26> LBL: h11 ARG0: x10 ]
   8           [ def_implicit_q_rel<20:26> LBL: h12 ARG0: x10 RSTR: h13 BODY: h14 ]
   9           [ _there_a_1_rel<20:26> LBL: h11 ARG0: e15 [ e SF: PROP TENSE: UNTENSED MOOD: INDICATIVE PROG: - PERF: - ] ARG1: x10 ] >
  10   HCONS: < h6 qeq h7 h13 qeq h11 > ]
```

## Formal Properties

As defined by [Copestake et al.
2005](https://www.cl.cam.ac.uk/~aac10/papers/mrs.pdf), MRS objects are
partly composed of Elementary Predications (EPs), which are defined as
the following 4-tuple:

EP : &lt; h, p, a, s &gt;

Where:

-   h is the handle, or label, of the EP

-   p is the relation, or ["predicate"](PredicateRfc)

-   a is a list of 0 or more variable arguments of the relation

-   s is a list of 0 or more scopal arguments of the relation

A MRS structure is the following triple:

MRS : &lt; gt, r, c &gt;

Where:

-   gt is the top handle (the label of the highest EP)
-   r is a bag of EPs
-   c is a bag of handle constraints

Modern usage of MRS, however, introduces several other elements that
were not discussed in Copestake et al. 2005, leading to these expanded
definitions:

EP : &lt; h, p, a, s, c &gt;

Where:

-   c is a constant value (e.g. a string, for numbers, names, etc.)

MRS : &lt; gt, ind, r, c, i &gt;

Where:

-   ind is an index (i.e. the top individual as opposed to the top
    handle)
-   i is a bag of individual constraints (i.e. ICONS)

The additional elements are explained below.

#### Constant Value

Proper names, like "Kim" or "IBM", do not always get their own
predicate, but rather their name value is a constant string on a
general-purpose named\_rel. The same thing happens with numbers and the
generic card\_rel. The value of a constant argument is not a variable,
handle, or hole, but just a string that is not reentrant to the MRS
graph. Most kinds of predications do not include a constant argument.

**Note for Developers**

The XML format for MRS clearly distinguishes &lt;constant&gt; and
&lt;var&gt; argument values, but other serializations do not make it as
clear. If one has access to grammar definition files, then there are a
definitions for the argument name for a constant argument
(\*value-feats\* for the LKB and mrs-value-feat for PET). These
definitions suggest that a predication may contain no more than one
constant argument. Without such definitions, a solution may be to look
for argument values that are quoted, or simply ones that don't look like
variables, and treat those as constant values.

#### INDEX

There is some debate about the status of INDEX. It is not part of the
formal definition of a complete MRS (see Copestake et al., 2005), hence
Ann has at times argued it should be suppressed when constructing an MRS
from its TFS description. On that point of view, INDEX is an element of
the composition process, but not the 'final' product.

Conversely, it has been argued (by Dan and Francis, among others) that
composition does not stop at the utterance level, i.e. if we were to
move into discourse-level analysis, we might still need access to INDEX.
Furthermore, in semantic transfer it is often convenient to have access
to the INDEX (even more so as the current ERG leaves the TOP
underspecified). In conclusion, as of mid-2011, I believe INDEX can be
considered a legitimate component of MRSs, even though it remains true
that it has a slightly different formal status than the others

#### Individual Constraints (ICONS)

Where handle constraints encode relations between holes and labels,
individual constraints encode relations between individual
(referential-index or eventuality) variables. One use of
[ICONS](IconsSpecs) is for encoding Information Structure (see [Song and
Bender,
2012](http://cslipublications.stanford.edu/HPSG/2012/song-bender.pdf)).
Individual Constraints are supported by most processors of MRS, but,
being relatively new, are not yet used by most grammars.

**Note for Developers**

Unlike handle constraints, individual constraints may use variables that
are not instantiated on a predication (e.g., for a dropped or contextual
predication). Furthermore, they do not always co-occur with any scopal
or non-scopal arguments.

## General Remarks

Predicate names are *not* case-sensitive, but constants (CARGs) are.
Furthermore, even though much current MRS manipulation software
maintains a distinction between double-quoted predicate names
(corresponding to Lisp strings) and non-quoted ones (corresponding to
Lisp symbols, often naming types in some hierarchy); this distinction is
not meaningful either and arguably should be suppressed in MRS in- and
output. More information is available at [PredicateRfc](PredicateRfc).

## Serialization Formats

##### Simple MRS

```
   1 MRS = "[" Top Index Rels Hcons "]"
   2 Top := "LTOP" ":" Handle
   3 Var = /[A-Za-z][^\d\s]*\d+/
```

-   *&lt;mrs&gt;* ::= "\[" "LTOP:" *&lt;var&gt;* "INDEX:" *&lt;var&gt;*
    \[ "\[" *&lt;vtype&gt;*
    *&lt;proplist&gt;* "\]" \] "RELS:" "&lt;" *&lt;eplist&gt;* "&gt;" "HCONS:" "&lt;" *&lt;hconss&gt;* "&gt;" "\]"

    *&lt;var&gt;* ::= /\[A-Za-z\]\[^\\d\\s\]\*\\d+/

    *&lt;vtype&gt;* ::= /\[A-Za-z\]\[^\\d\\s\]\*/

    *&lt;proplist&gt;* ::= (*&lt;prop&gt;* *&lt;val&gt;*)\*

    *&lt;prop&gt;* ::= /\[^\\s\]+:/

    *&lt;val&gt;* ::= /\[^\\s\]+/

    *&lt;eplist&gt;* ::= *&lt;ep&gt;*\*

    *&lt;ep&gt;* ::= "\[" *&lt;pred&gt;* *&lt;roles&gt;* "\]"

    *&lt;pred&gt;*
    ::= (*&lt;realpred&gt;*\|*&lt;grammarpred&gt;*)\[*&lt;span&gt;*\]

    *&lt;realpred&gt;* ::= /^"\_((\\\\")\|\[^"\]\*)\*\_rel"/

    *&lt;grammarpred&gt;* ::= /\\w+\_rel/

    *&lt;span&gt;* ::= /&lt;(-)?\\d+:(-)?\\d+&gt;/

    *&lt;roles&gt;* ::= *&lt;role&gt;*\*

    *&lt;role&gt;* ::= "LBL:" *&lt;var&gt;* \| "CARG:" *&lt;string&gt;*
    \| *&lt;rolename&gt;* *&lt;var&gt;* \["\[" *&lt;vtype&gt;*
    *&lt;proplist&gt;* "\]"\]

    *&lt;rolename&gt;* ::= /\[^\\s\]+:/

    *&lt;string&gt;* ::= "string" \| *&lt;starredstring&gt;* \|
    *&lt;quotedstring&gt;*

    *&lt;starredstring&gt;* ::= /\\\*\\w\*\\\*/

    *&lt;quotedstring&gt;* ::= /"((\\\\")\|\[^"\]\*)\*"/

    *&lt;hconss&gt;* ::= *&lt;hcons&gt;*\*

    *&lt;hcons&gt;* ::= *&lt;var&gt;* *&lt;relation&gt;* *&lt;var&gt;*

    *&lt;relation&gt;* ::= "qeq" \| "lheq" \| "outscopes"

##### Indexed MRS

-   *&lt;mrs&gt;* ::= "&lt;" &lt;ltop&gt; "," &lt;index&gt; ","
    &lt;rels&gt; "," &lt;hcons&gt; "&gt;"

    *&lt;ltop&gt;* ::= &lt;var&gt;

    *&lt;index&gt;* ::= &lt;var&gt;

    *&lt;rels&gt;* ::= "{" "}" \| "{" \[&lt;rel&gt; ","\]\* &lt;rel&gt;
    "}"

    *&lt;rel&gt;* ::=
    &lt;varname&gt;":"&lt;predname&gt;"("\[&lt;arg&gt;","\]\*
    &lt;arg&gt;")"

    *&lt;arg&gt;* ::= &lt;var&gt; \| &lt;string&gt; \| &lt;constname&gt;

    *&lt;var&gt;* ::= &lt;varname&gt;\[":"&lt;constname&gt;\]\*

    *&lt;hcons&gt;* ::= "{" "}" \| "{" \[&lt;qeq&gt; ","\]\* &lt;qeq&gt;
    "}"

    *&lt;qeq&gt;* ::= &lt;varname&gt; &lt;relnname&gt; &lt;varname&gt;

------------------------------------------------------------------------

[CategoryInformalism](CategoryInformalism)
