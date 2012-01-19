# Request For Comments: MRS

## Overview

## Formal Properties

Required properties:

-   TOP
-   INDEX
-   RELS
-   HCONS

Note that there is debate about the status of INDEX. It is not part of
the formal definition of a complete MRS (see Copestake et al., 2005),
hence Ann has at times argued it should be suppressed when constructing
an MRS from its TFS description. On that point of view, INDEX is an
element of the composition process, but not the 'final' product.

Conversely, it has been argued (by Dan and Francis, among others) that
composition does not stop at the utterance level, i.e. if we were to
move into discourse-level analysis, we might still need access to INDEX.
Furthermore, in semantic transfer it is often convenient to have access
to the INDEX (even more so as the current ERG leaves the TOP
underspecified). In conclusion, as of mid-2011, I believe INDEX can be
considered a legitimate component of MRSs, even though it remains true
that it has a slightly different formal status than the others

## General Remarks

Predicate names are *not* case-sensitive, but constants (CARGs) are.
Furthermore, even though much current MRS manipulation software
maintains a distinction between double-quoted predicate names
(corresponding to Lisp strings) and non-quoted ones (corresponding to
Lisp symbols, often naming types in some hierarchy); this distinction is
not meaningful either and arguably should be suppressed in MRS in- and
output.

## Syntaces

##### Simple MRS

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
