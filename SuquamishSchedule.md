# DELPH-IN 2011 Summit Schedule

This page has the Schedule for the \[wiki:[SuquamishTop](SuquamishTop)
Suquamish\] meeting.

25-27 will be for Plenary sessions with 28-29 for small group
discussions. The business meeting will be on the afternoon of the 27th.

Break and meal times and transportation:

|                              |                                                                           |
|------------------------------|---------------------------------------------------------------------------|
| *Saturday 6/25*              | (Meet off site at the [SuquamishCommunityHouse](SuquamishCommunityHouse)) |
| 9:30                         | Shuttles depart from Clearwater                                           |
| 10:00-12:30                  | 9 site updates (coffee available in the meeting room)                     |
| 12:30-1:30                   | Lunch                                                                     |
| 1:30-3:30                    | MT (UW, NTU); Discussion Afternoon session 1                              |
| 3:30-4:00                    | Coffee break                                                              |
| 4:00-6:00                    | Applications: Afternoon session 2                                         |
| 6:00                         | Shuttles depart for Clearwater                                            |
| *Sunday 6/26*                |                                                                           |
| 9:00-10:30                   | Grammar Engineering; Discussion Morning session 1                         |
| 10:30-11:00                  | Coffee break                                                              |
| 11:00-12:00                  | Mandarin Morning session 2                                                |
| 12:00-1:00                   | Lunch                                                                     |
| 1:00-3:00                    | Resources Afternoon session (coffee available in the meeting room)        |
| 3:00                         | Shuttle departs for excursion                                             |
| 4:00-9:00                    | Excursion to Tillicum Village                                             |
| *Monday 6/27-Wednesday 6/29* |                                                                           |
| 9:00-10:30                   | Processing Morning session 1                                              |
| 10:30-11:00                  | Coffee break                                                              |
| 11:00-12:30                  | Tools; Discussion Morning session 2                                       |
| 12:30-1:30                   | Lunch                                                                     |
| 1:30-3:00                    | Processing; 2 Discussions Afternoon session 1                             |
| 3:00-3:30                    | Coffee break                                                              |
| 3:30-5:30                    | Demos; Business Meeting Afternoon session 2                               |

[TableOfContents](/TableOfContents)

## Talks

### Site Updates

-   *Trondheim* Dorothee Beermann

-   *NTU: Multilingual Processing* [FrancisBond](FrancisBond)

-   *Washington* [EmilyBender](EmilyBender)

-   *Oslo* [StephanOepen](StephanOepen)

-   *Stanford* [DanFlickinger](DanFlickinger)

-   *DFKI/Coli* [YiZhang](YiZhang)

-   *Melbourne* [TimBaldwin](TimBaldwin)

-   *KHU* "Developing an MT system through Deep Language Processing"
    Jong-Bok Kim, Jaehyung Yang, Francis Bond, Emily Bender, Peter
    Sells, Sanghoun Song

-   *NLX* João Silva

### Talks and Demos

-   *\[wiki:[MtJaen](MtJaen) [JaEn](/JaEn)\] --- large scale rule
    acquisition* [PetterHaugereid](PetterHaugereid)

-   *Minimal Recursion Semantics and Query-Focused Text Summarization*
    Prescott Klassen (University of Washington CLMA Student)

-   *Deep DARE: Dependency Graphs as a Generic Interface between Parsers
    and Relation Extraction Rule Learning* Peter Adolphs, Feiyu Xu, Hans
    Uszkoreit and Hong Li (DFKI: Yi Zhang)

-   *Minimally Supervised Domain-Adaptive Parse-Reranking for Relation
    Extraction* Feiyu Xu, Hong Li, Yi Zhang and Hans Uszkoreit (DFKI: Yi
    Zhang)

-   *Update on grammar-checking in sentence composition using the ERG*
    Dan

-   \- short presentation on gDelta: visualsing grammar changes

-   \- short presentation on treebank search

-   unsupervised parse selection Rebecca

-   domain adaptation/tree blazing (Andy, channelled by Tim or Rebecca)

-   Metagrammar engineering in a multi-lingual context"
    [AntskeFokkens](AntskeFokkens) (long)

-   *Matrix Odin Mash-up: Potential for automated grammar generation
    from linguistically rich data* David Wax

-   *n-Way unification* [GlennSlayden](GlennSlayden)

    *Abstract*

    -   The unification of directed acyclic graphs (DAG) representing
        linguistic Typed Feature Structures (TFS) is the most costly
        computational operation in the processing of unification
        grammars. Parsing a simple sentence with a competent natural
        language grammar can involve hundreds of thousands of
        unification operations, each operating on graphs of several
        hundred nodes or more. This intense computational sink has
        motivated considerable research into algorithms for efficient
        DAG unification. Tomabechi (1991, 1992) describes an algorithm
        which exhibits no over-copying; accordingly, is used by most
        modern unification parsers. In this work, I present a new
        unification algorithm, n-way unification, that improves on this
        method by further reducing the space required for scratch fields
        and the time consumed traversing coreference forwarding chains.
        By postponing descent into any substructures for which
        reentrancies are not yet resolved, the algorithm computes a
        unilateral, monotonic traversal through any number of TFS
        arguments, reducing the complexity of accounting for coreference
        chains. This descent ensures that verifying type compatibility
        or writing new structure at each variable-arity set of nodes is
        definitive, allowing the related scratch fields to be discarded
        posthaste. Additionally, because the algorithm requires no
        temporary storage in the argument TFSes, it is inherently
        thread-safe. To find the descent, n-way unification takes as
        input, for each argument TFS, a tally of reentrancies for each
        coreference equivalence class. These reference sets are
        invariant for the life of each TFS, and they permit the
        algorithm to descend into coreferenced substructures only when
        no further nodes can join their introducing equivalence class. I
        show that the set of tallies is a trivial byproduct of producing
        the new structures, allowing the approach to be sustained.

-   *\[wiki:[BirdsofaFeather2011](BirdsofaFeather2011) Birds of a
    feather report\]*

-   *Multilingual Parallel Corpus Annotation: using the Little Prince*
    Sanghoun Song and Varya Gracheva (UW)

-   *Using Information Structure to Improve MT* Sanghoun Song (UW)

-   *Reliability metrics and validation tools for datasets with deep
    linguistic information* Sérgio Castro (NLX)

-   *Status Report on the Mandarin Chinese Grammar (MCG)*
    [YiZhang](YiZhang)

-   *Large-scale corpus-driven PCFG approximation of ERG: 50 million
    trees, is it enough?* [YiZhang](YiZhang)

-   *Assigning lexical types with tree kernels* João Silva

-   *Developing reliability metrics and validation tools for datasets
    with deep linguistic information* Sérgio (channeled by João Silva)

-   *PanLex: A Panlingual Lexicon* Jonathan Pool and Susan Colowick
    (Utilika Foundation) 26th afternoon

    *Abstract*

    -   PanLex, now under development at Utilika Foundation, is a
        panlingual lexical translation graph. It currently documents
        translations among about 17 million lemmas in about 6 thousand
        language varieties. PanLex originated in 2005 with research on
        lexical translation inference at the Turing Center of the
        University of Washington. It is implemented as a PostgreSQL
        database offering limited web and API access for content
        contribution, editing, and retrieval. Interns from six
        universities are currently extending its features.

        The design of PanLex permits lexical data of variable depth, to
        accommodate shallow data and thus promote panlingual coverage.
        PanLex links translations from diverse sources, permitting
        algorithmic translation inference (demo). Annotations of word
        class, domain, explanatory definition, and other metadata
        support lexical disambiguation. The provenance of each fact in
        the database is documented.

        Potential applications of PanLex translation include
        summarization, search, tagging, messaging, telemedicine, and
        games. Utilika Foundation welcomes help with the integration of
        PanLex into multilingual grammar engineering, and with the
        exploitation of grammar engineering for the enrichment of
        PanLex.

## Topics

-   *Long-term planning, for both software maintenance and the long-term
    health of the DELPH-IN consortium* [RebeccaDridan](RebeccaDridan)

## Discussions

-   Formal specifications of file formats (e.g., what is a well-formed
    representation of an MRS) (UW)

-   Grammar catalogue++: What can we do with scripts? (UW)

-   Grammar indexing/documentation: How can we annotate grammars to map
    constraints to phenomena? (UW)

-   Shared C++ MRS library/tools Yi (shared Python/PERL tools ---
    Francis)

-   MRS/![WordNet](/WordNet) integration

### Small group activities

-   Slavic Matrix

-   Seeking to AGREE: Glenn & clients loading grammars into his system

-   Summarization/Q&A SIG

-   *KRG (Korean Resource Grammar) and an MT system/Korean MT project*
    Jong-Bok Kim and Sanghoun Song

-   Adding phenomena listings to grammar catalogue

-   Removing English residue from the Grammar Matrix core grammar

-   "Treebanking with DELPH-IN grammars" Dan (60-90 m)

## Organization

-   Francis Bond (NTU) Program Chair
-   Stephan Oepen (Oslo) Program Chair
-   Emily M. Bender (UW) Local Organizer
