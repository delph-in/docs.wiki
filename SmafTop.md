# Overview

SMAF is the name given to the XML-input format for use with the DELPH-IN
deep processors. A SMAF document describes a segment (generally, a
sentence) of data packaged for input to a deep processor/parser such as
the LKB or PET. SMAF is an amalgamation of ideas taken from
\[<http://atoll.inria.fr/perl/maf/mafhelp.html> MAF\], the HoG system
([HeartofgoldTop](HeartofgoldTop)), and
\[<http://www.cl.cam.ac.uk/~bmw20/Papers/NLPXML06-SAF.pdf> SAF\], and
incorporates RMRS XML.

SMAF follows the principles of standoff annotation. This means that:

-   the SMAF standoff document exists separately to the *primary data*
    document;

-   standoff pointers (in SMAF these are character pointers) link
    annotations in the standoff document to regions of the *primary
    data*.

Each SMAF document describes a segment of the primary data for input to
a deep parser (such a segment typically corresponds to the notion of a
sentence). The following properties are global to a SMAF document:

-   either **document** (URL link to primary data) or **text** (embedded
    primary data, for convenience)... (or both, in which case document
    takes precedence)

-   an optional **addressing** scheme, defaulting to **char** (**char**
    = Unicode character pointer; **xpoint** = xpoint-based consisting of
    XPath-expression and character/node offset)

-   OLAC-compatible metadata: document **identifier**, plus optional
    **creator**, **created** \[timestamp\],...

-   a global span (**cfrom**/**cto**)

-   a single global **lattice**, consisting of

    -   specified **init**(ial) and **final** nodes

    -   a set of **edge**s, each describing an annotation over the
        primary data

Properties of each **edge**:

-   an **id**entifier

-   a **type** (eg. **token**, **pos**, **namedEntity**,
    **morpho**syntax, ...)

-   a **source** and a **target** node in lattice

-   \[optional\] a span (defined by standoff pointers **cfrom**/**cto**)

-   \[optional\] **deps**, a set of edge ids corresponding to edges on
    which the current edge has a dependency

-   plus the actual content of the annotation, consisting of a
    combination of the following elements:
    -   simple **slot** elements: each consists of a **name** part (eg.
        surface, weight, tagset, tag, ...) and a **value** string

    -   complex features structure (**fs**) elements: these may be
        typed, and the format is compatible with the TEI/ISO standard
        (FSR)

    -   complex **rmrs** elements: following the [RmrsDtd](RmrsDtd).

# SMAF/LKB

-   The function parse will take SMAF XML as input directly.

-   The function run-parse-server will cause the LKB to enter a socket
    server mode. Input: SMAF XML. Output: XML containing RMRS analyses.
    Input/output segment delimiter: CONTROL-Q.

# SMAF/PET

\[in progress...\]

# SMAF configuration

On receiving a SMAF document as input, a deep parser will map the SMAF
object into internal data structures. The format has been designed so
that this mapping is reasonably straightforward for specific deep parser
implementation + grammar combinations (but also general enough to
abstract over the specifics of individual software components and
grammars). Although many SMAF properties map fairly directly into the
internal data structures of individual processors, a certain amount of
configuration is required to make this go smoothly.

The lattice structure of the edges (source, target) and inter-edge
dependencies (deps) can be mapped straightforwardly into internal data
structures of a chart parser. The cfrom/cto properties of edges may be
copied as is.

However, configuration is necessary to correctly map content (slots,
fs's, rmrs's) into internal data structures. The edge type may be used
to configure and constrain this mapping (eg. the content expected for a
token edge sill differ to that for a pos edge will differ to that for a
named-entity edge etc.).

Sample SMAF configuration settings:

    ;; PROCESSOR settings

    token.[] -> edgeType='tok' tokenStr=content
    wordForm.[] -> edgeType='morph' stem=content.stem partialTree=content.partial-tree
    pos.[] -> edgeType='morph'
    oscar.[] -> edgeType='tok+morph' tokenStr=content.surface

    ;; GRAMMAR settings

    ;; "slot" definitions

    define gMap.type ()

    ;; syn(sem) type

    oscar.[type='compound'] -> gMap.type='n_proper_nale'
    oscar.[type='substance'] -> gMap.type='n_proper_nale'
    oscar.[type='element'] -> gMap.type='n_proper_nale'
    oscar.[type='namender'] -> gMap.type='n_proper_nale'
    oscar.[type='adjective'] -> gMap.type='adj_intrans_nale'

    ;; semantics (REL + CARG)

    oscar.[] -> rmrs=rmrs

# SAMPLE token EDGE

       <edge type='token' id='t1' cfrom='0' cto='6' source='v0' target='v1'>
        <slot name='surface'>Andrew</slot>
       </edge>

Suitable content:

-   slot named *surface*

-   (slot named *weight* ???) \[should in fact all edges allow this???\]

Map to:

-   software-component-internal token edge value

# SAMPLE pos EDGE

       <edge type='pos' id='p1' deps='t1' source='v0' target='v1'>
         <slot name='weight'>0.5</slot>
         <slot name='tagset'>CLAWS</slot>
         <slot name='tag'>NNP</slot>
       </edge>

Suitable content:

-   slot *weight* \[real number\]

-   slot *tagset*

-   slot *tag*

Map to:

-   *weight* to software-component-internal edge value

-   *tag* to grammar-specific type

# SAMPLE named entity EDGE

       <edge type='namedEntity' id='n1' cfrom='10' cto='20' source='v0' target='v1'>
        <slot name='weight'>0.567</slot>
        <slot name='surface'>1987 to 1997</slot>
        <fs type='timespan'>
           <f name='from'>
              <fs type='point'>
                <f name='year'>
                  <fs type='1987'/>
                </f>
              </fs>
           </f>
           <f name='to'>
              <fs type='point'>
                <f name='year'>
                  <fs type='1997'/>
                </f>
              </fs>
           </f>
         </fs>
         <!-- OR: can we use RMRS in place of above FS? -->
       </edge>

Suitable content:

-   slot *weight* \[real number\]

-   slot *surface*

-   single typed FS

Maps to:

-   *weight*, *surface* to software-component-internal data value

-   top type of FS to grammar-specific type

-   ... + individual path-value pairs of SMAF FS to grammar-specific
    path-value pairs ???

-   ... could FS above equally well be RMRS ???

# SAMPLE external morphosyntax EDGE

       <edge type='morph' deps='t1' source='v0' target='v1'>
        <slot name='weight'>0.5</slot>
        <slot name='tagset'>morph</slot>
        <slot name='reduced'>SMILE</slot>
        <!-- plus... FS along lines of MAF? -->
        <!-- or... RMRS encoding morpho info? -->
       </edge>

Suitable content:

-   slot *weight*

-   slot *tagset*

-   slot *reduced* (reduced form, generally lemms)

-   FS describing morphosyntactic features

-   ... OR RMRS describing morphosyntactic features (if applicable)

Maps to:

-   *weight*, *reduced* to software-component-internal data values

-   *tagset* specifies how FS should be interpreted???

-   FS maps to grammar-specific type, according to *tagset*

-   ... OR RMRS injected at grammar-specific internal FS path ?

...

# Software-component-specific SMAF mappings

Each deep processor implementing SMAF XML input implements a set of
"closed" mappings, and a partially-configurable set of "open" mappings.
The "closed" set of mappings is applicable to those aspects of SMAF
hardwired into the SMAF spec (read DTD). The "open" set of mappings must
be specified per edge type. Eg. \[format=TYPE:SLOT\] \*.weight,
\*.surface, morph.reduced must map to specific internal values,
independent of the grammar running.

Specify "open" mappings in a config file such as: smaf\_config.lkb,
smaf\_config.pet, ...

# Grammar-specific SMAF mappings

Each grammar must specify mappings appropriate to the type system of an
individual grammar. Eg.

    # define gMap.* mappings
    define gMap.type ()
    define gMap.fromYear (foo bar)

    # define sMap.* mappings
    define sFsMap.type ()
    define sFsMap.fromYear (some path)
    define sFsMap.morphA (some2 path2)

    pos.[tag='NN' tagset='CLAWS4'] -> gMap.type=some_grammar_type
    namedEntity.[sFsMap.type='city'] -> gMap.type=some_other_grammar_type
    namedEntity.[sFsMap.fromYear='from.year'] ->  gType.fromYear=content.fstype
    morph.[tagset='CLAWS5' sFsMap.morphA=fs_type='xxx'] => gMap.type=another_grammar_type

\[expand me...\]

Specify these mappings in a config file such as:
smaf\_config.erg,smaf\_config.norsource, smaf\_config.jacy,
smaf\_config.jap, ...

# SMAF DTD

See [SmafDtd](SmafDtd).

# Sample SMAF Document

See [SmafSample](SmafSample).
