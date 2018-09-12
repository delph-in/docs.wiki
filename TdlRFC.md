Type Description Language and other aspects of DELPH-IN Joint Reference
Formalism

Contents

1.  [TDL File Syntax](#TDL_File_Syntax)
2.  [TDL File Interpretation and
    Conventions](#TDL_File_Interpretation_and_Conventions)
    1.  [Layout of a type definition](#Layout_of_a_type_definition)
    2.  [Types versus instances](#Types_versus_instances)
    3.  [Specifying the text encoding](#Specifying_the_text_encoding)
    4.  [Feature interpretation of
        lists](#Feature_interpretation_of_lists)
    5.  [Type documentation](#Type_documentation)
    6.  [Case sensitivity](#Case_sensitivity)
3.  [Notes for implementation](#Notes_for_implementation)
    1.  [DocStrings](#DocStrings)
    2.  [Comments](#Comments)
4.  [Open Questions](#Open_Questions)
5.  [Discussions](#Discussions)

## TDL File Syntax

Productions are separated into thematic sections. ALL-CAPS rule names
are for non-content terminals, which appear at the bottom of the
description.

```
   1 # File Contents
   2 
   3 TdlTypeFile  := ( TypeDef | TypeAddendum | Spacing )* EOF
   4 TdlRuleFile  := ( LexRuleDef | LetterSet | WildCard | Spacing )* EOF
   5 
   6 # Types and Lexical Rules
   7 
   8 TypeDef      := TypeName DEFOP TypeDefBody DOT
   9 TypeAddendum := TypeName ADDOP AddendumBody DOT
  10 TypeName     := Identifier Spacing
  11 
  12 LexRuleDef   := LexRuleId DEFOP Affix? TypeDefBody DOT
  13 LexRuleId    := Identifier Spacing
  14 
  15 # Identifiers are used in several patterns
  16 #
  17 # Note: For some processors, like the LKB, there may be "break characters"
  18 #       defined which determine what is allowed within an identifier.
  19 
  20 Identifier   := /[^\s.:<=&,#[]$()>!^\/]+/
  21 
  22 # Definition Bodies (top-level conjunctions of terms)
  23 #
  24 # Note: Definition bodies are most simply Conjunctions, but several
  25 #       variations require special productions:
  26 #
  27 #       (1) """DocStrings""" may precede any top-level Term or the final DOT
  28 #       (2) TypeDef and LexRuleDef require at least one TypeName
  29 #       (3) TypeAddendum may use a DocString in place of a Conjunction
  30 #           
  31 
  32 TypeDefBody  := TypedConj DocString?
  33 AddendumBody := DocConj DocString? | DocString
  34 
  35 # Note: To accommodate TypeDefBody and AddendumBody, three special
  36 #       conjunctions are added:
  37 #
  38 #       (1) TypedConj has an obligatory TypeName term
  39 #       (2) FeatureConj excludes type terms (including strings, etc.)
  40 #       (3) DocConj is a regular conjunction with optional DocStrings
  41 #
  42 #       Note that FeatureConj is only necessary to reduce ambiguity (e.g.,
  43 #       for LALR parsing); if ambiguity is allowed, DocConj may be used.
  44 
  45 TypedConj    := ( FeatureConj AND )? DocString? TypeName ( AND DocConj )?
  46 FeatureConj  := DocString? FeatureTerm ( AND DocString? FeatureTerm )*
  47 DocConj      := DocString? Term ( AND DocString? Term )
  48 
  49 # Note: The DocString pattern may span multiple lines
  50 
  51 DocString    := /"""([^"\\]|\\.|"(?!")|""(?!"))*"""/ Spacing
  52 
  53 # Terms and Conjunctions
  54 
  55 Conjunction  := Term ( AND Term )*
  56 Term         := TypeTerm | FeatureTerm | Coreference
  57 TypeTerm     := TypeName
  58               | DQString
  59               | QSymbol
  60               | Regex
  61 FeatureTerm  := Avm
  62               | DiffList
  63               | ConsList
  64 
  65 DQString     := /"([^"\\]|\\.)*"/ Spacing
  66 QSymbol      := "'" Identifier Spacing
  67 Regex        := "^" /([^$\\]|\\.)*/ "$"
  68 
  69 Avm          := AVMOPEN AttrVals? AVMCLOSE
  70 AttrVals     := AttrVal ( COMMA AttrVal )*
  71 AttrVal      := AttrPath SPACE Conjunction
  72 AttrPath     := Attribute ( DOT Attribute )*
  73 Attribute    := Identifier Spacing
  74 
  75 DiffList     := DLOPEN Conjunctions? DLCLOSE
  76 ConsList     := CLOPEN ( Conjunctions ConsEnd? )? CLCLOSE
  77 ConsEnd      := COMMA ELLIPSIS | DOT Conjunction
  78 Conjunctions := Conjunction ( COMMA Conjunction )*
  79 
  80 Coreference  := "#" Identifier Spacing
  81 
  82 # Letter-sets, Wild-cards, and Affixes
  83 #
  84 # Note: spacing is sensitive within these patterns, so many non-content
  85 #       terminals are used directly with an explicit SPACE instead of in
  86 #       a production with Spacing.
  87 
  88 LetterSet    := "%(letter-set" SPACE? LetterSetDef SPACE? ")"
  89 WildCard     := "%(wild-card" SPACE? WildCardDef SPACE? ")"
  90 LetterSetDef := "(" LetterSetVar SPACE Characters ")"
  91 WildCardDef  := "(" WildCardVar SPACE Characters ")"
  92 LetterSetVar := /![^ ]/
  93 WildCardVar  := /\?[^ ]/
  94 Characters   := /([^)\\]|\\.)+/
  95 
  96 # Note: When a LetterSetVar is used in an AffixMatch, the same LetterSetVar
  97 #       in the AffixSub copies the matched character, in order, so there
  98 #       should be the same number of LetterSetVars in both, but this is not
  99 #       captured in the syntax.
 100 
 101 Affix        := AffixClass AffixPattern+ Spacing
 102 AffixClass   := "%prefix" | "%suffix"
 103 AffixPattern := SPACE? "(" AffixMatch SPACE AffixSub ")"
 104 AffixMatch   := NullChar | CharList
 105 AffixSub     := CharList
 106 NullChar     := "*"
 107 CharList     := ( LetterSetVar | WildCardVar | AffixChar )+
 108 AffixChar    := /([^!?\s*\\]|\\[^ ])+/
 109 
 110 # Whitespace and Comments
 111 #
 112 # Note: SPACE and BlockComment may span multiple lines
 113 
 114 Spacing      := SPACE? Comment*
 115 SPACE        := /\s+/
 116 Comment      := ( LineComment | BlockComment ) SPACE?
 117 LineComment  := /;.*$/
 118 BlockComment := "#|" /([^|\\]|\\.|\|(?!#))*/ "|#"
 119 
 120 # Non-content Terminals
 121 
 122 DEFOP        := ":=" Spacing
 123 ADDOP        := ":+" Spacing
 124 DOT          := "." Spacing
 125 AND          := "&" Spacing
 126 COMMA        := "," Spacing
 127 AVMOPEN      := "[" Spacing
 128 AVMCLOSE     := "]" Spacing
 129 DLOPEN       := "<!" Spacing
 130 DLCLOSE      := "!>" Spacing
 131 CLOPEN       := "<" Spacing
 132 CLCLOSE      := ">" Spacing
 133 ELLIPSIS     := "..." Spacing
 134 EOF          := ""  # end-of-file
```

## TDL File Interpretation and Conventions

### Layout of a type definition

### Types versus instances

### Specifying the text encoding

The text encoding of TDL files can be specified using a special comment
on the first line of the file, as is done with many scripting languages.
For instance, the following sets the encoding to UTF-8:

```
   1 ; -*- coding: utf-8 -*-
```

In some TDL files, attributes specific to the
[Emacs](https://www.gnu.org/software/emacs/) text editor may be
included:

```
   1 ;;; -*- Mode: tdl; Coding: utf-8; indent-tabs-mode: nil; -*-
```

### Feature interpretation of lists

The &lt; ... &gt; and &lt;! ... !&gt; shorthand for lists ("cons lists")
and diff-lists, respectively, correspond to normal attribute-value
pairs. The implementation relies on an encoding scheme where the first
list item (the list's head) is at the feature FIRST while the rest of
the list (the tail) is defined recursively under the feature REST (e.g.,
REST.REST.FIRST is the third element). The types associated with open
and closed lists, and sometimes even the feature names, are configurable
by the grammar.

|                        |               |                     |                    |
|------------------------|---------------|---------------------|--------------------|
| **entity**             | **example**   | **LKB config**      | **ACE config**     |
| cons-list type         | \*cons\*      | (not configurable)  | cons-type          |
| open list type         | \*list\*      | \*list-type\*       | list-type          |
| closed list type       | \*null\*      | \*empty-list-type\* | null-type          |
| diff-list type         | \*diff-list\* | \*diff-list-type\*  | diff-list-type     |
| list head feature      | FIRST         | \*list-head\*       | (not configurable) |
| list tail feature      | REST          | \*list-tail\*       | (not configurable) |
| diff-list list feature | LIST          | \*diff-list-list\*  | (not configurable) |
| diff-list last feature | LAST          | \*diff-list-last\*  | (not configurable) |

For the examples below, I use the values defined in the above table,
which are taken from the ERG.

#### Cons Lists

Regular cons lists may be open (extendable) or closed (fixed-length).
The type of an open list as interpreted by, e.g., &lt; ... &gt;, is
\*list\* (rather, the defined open list type), but in hand-written TDL a
subtype of \*list\* is often used, such as \*cons\*.

```
   1 ; an empty list is terminated (always empty)
   2 [ ATTR < > ]             =>  [ ATTR *null* ]
   3 ; single item goes on FIRST attribute and REST is terminated
   4 [ ATTR < a > ]           =>  [ ATTR *list* & [ FIRST a,
   5                                                REST *null* ] ]
   6 ; items after the first go on (REST.)+FIRST
   7 [ ATTR < a, b > ]        =>  [ ATTR *list* & [ FIRST a,
   8                                                REST [ FIRST b,
   9                                                       REST *null* ] ] ]
  10 ; an empty list with ... is not terminated
  11 [ ATTR < ... > ]         =>  [ ATTR *list* ]
  12 ; this also works with items on the list
  13 [ ATTR < a, ... > ]      =>  [ ATTR *list* & [ FIRST a,
  14                                                REST *list* ] ]
  15 ; the . delimiter allows a non-*list*, non-*null* value for the last REST
  16 [ ATTR < a . #coref > ]  =>  [ ATTR *list* & [ FIRST a,
  17                                                REST #coref ] ]
```

#### Diff Lists

Diff lists are regular lists under a LIST attribute, and LAST points to
the last item. Diff lists don't support the unterminated-list
functionality of cons lists, but they allow for appending lists of
arbitrary size (see [GeFaqDiffList](GeFaqDiffList)).

```
   1 [ ATTR <! !> ]           =>  [ ATTR *diff-list* & [ LIST #coref,
   2                                                     LAST #coref ] ]
   3 
   4 [ ATTR <! a !> ]         =>  [ ATTR *diff-list* & [ LIST *list* & [ FIRST a,
   5                                                                     REST #coref ],
   6                                                     LAST #coref ] ]
```

### Type documentation

TDL definitions allow documentation strings ("docstrings") before any
term in the top-level conjunction or before the terminating dot (.)
character:

    n_-_c_le := n_intr_lex_entry
    """Intransitive count noun (icn)
    <ex>The dog barked.
    <nex>Much dog bark.""".

Before docstrings became well-supported, LTDB supported documentation in
comments (normally preceding the documented type):

```
   1 ; <type val="case-p-lex-np-to">
   2 ; <name-ja>承名詞目的格助詞ト
   3 ; <description>case-p-lex-np-woを参照。このtypeは助詞「と」。
   4 ; <ex>部長 と 会う
   5 ; <nex>ゆっくり と 進む
   6 ; <todo>
   7 ; </type>
   8 case-p-lex-np-to := case-p-lex-np &
   9  [SYNSEM.LOCAL.CAT.HEAD.CASE to].
```

### Case sensitivity

#### Case Sensitive

-   Things inside quotes (NB: strings passed from TFS world into MRS can
    be treated as case insensitive in MRS processing (i.e. as predicate
    symbols, but not CARGs)

#### Case Insensitive

-   Everything in TDL not inside of quotes.
-   Lexicon look-up.
    -   Proper names?
    -   Acronyms?
-   .. approach these with token-mapping (preserve the info, and then
    downcase anyway)

#### Unknown

-   Orthographic subrules (agree: case sensitive, ACE: \[intended\] case
    insensitive)

Notes: Arguments for case insensitive include shouting (call caps);
Arguments for case sensitive include the use of upper case vowels in
vowel harmony languages (linguistic representations, not orthography)

## Notes for implementation

### DocStrings

Multiple docstrings may be present on a single definition, but only the
first one encountered on a definition is considered its primary
docstring, and implementers are free to store or discard the other doc
strings as they see fit. Docstrings on type-addenda should be
concatenated with a newline to the previous docstring(s), or appended to
a list of docstrings, associated with the type.

### Comments

The syntax description above allows for comments anywhere that
separating whitespace is allowed (not including those within strings,
regular expressions, letter sets, etc.). This includes within a dotted
attribute path (e.g.,
\[ SYNSEM \#\| comment \|\# . \#\| comment \|\# LOCAL ... \]), although
grammar developers may want to use this flexibility sparingly.

## Open Questions

1\. The ^ character is used to signal "expanded-syntax" in the LKB, but
is this only used for regular expressions? Are there other expanded
syntaxes? Do non-LKB processors support them? (see [this
thread](http://lists.delph-in.net/archives/developers/2009/thread.html#1082)
on the 'developers' mailing list)

2\. Are instances distinguishable from types? Are they (other other
entities) restricted to having exactly one supertype?

## Discussions

-   [ParisDefeasibleConstraints](ParisDefeasibleConstraints)

-   [StanfordDefaults](StanfordDefaults)

-   [(Diff)List Appends in TDL](http://www.delph-in.net/2017/append.pdf)

-   [Mailing list discussion about docstrings
    (Feb 2006)](http://lists.delph-in.net/archives/developers/2006/000419.html)

-   [Mailing list discussion about type addenda
    (Jul 2006)](http://lists.delph-in.net/archives/developers/2006/000550.html)

-   [Mailing list discussion about docstrings
    (Mar 2007)](http://lists.delph-in.net/archives/developers/2007/000762.html)

-   [Mailing list discussion about docstrings
    (Sep 2007)](http://lists.delph-in.net/archives/developers/2007/000868.html)

-   [Mailing list discussion about the :+ and :&lt; operators
    (Nov 2008)](http://lists.delph-in.net/archives/developers/2008/001037.html)

-   [Mailing list discussion about regular expressions in TDL
    (Jan 2009)](http://lists.delph-in.net/archives/developers/2009/001082.html)

-   [Mailing list discussion about TDL syntax
    (Jul 2018)](http://lists.delph-in.net/archives/developers/2018/002754.html)

-   [Mailing list discussion about docstrings
    (Aug 2018)](http://lists.delph-in.net/archives/developers/2018/002792.html)
