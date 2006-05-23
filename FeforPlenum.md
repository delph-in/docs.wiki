prepared to present:

-   update on various bits and pieces I've been doing relating to deep
    lexical acquisition for the ERG and JACY (Tim Baldwin)

-   morphology (Ann Copestake)

-   Whence the Matrix? (Emily Bender)

-   [NorSource](/NorSource): current state, development issues (Lars
    Hellan, Dorothee Beermann)

-   update on what has been done in Linköping since we last met. This
    would basically include the work on the BiTSE Swedish-English
    grammar and the NL1 project by Martin Magnusson, a PhD student here,
    who has integrated LKB with the theorem prover SNARK and Temporal
    Action Logic (Lars Ahrenberg)

-   application of our HPSG parser to text retrieval (Yusuke Miyao)

-   latest results from the Hinoki project at NTT (Francis Bond et al.)

-   the Heart of Gold developments and future plans (Ulrich Schaefer)

-   update of the Spanish grammar, including integration of external
    shallow NLP component (Montserrat Marimon)

-   benefits of using the LKB and grammar engineering for field
    linguists and how these can benefit their fieldwork, data
    collection, and descriptive analyses (Steven Moran)

-   update of the French grammar (Jesse Tseng)

-   prospects and challenges for deep processing (Hans Uszkoreit)

-   overview of where we are in LOGON and our bi-directional exchange of
    software and resources with DELPH-IN (Stephan Oepen)

-   realization ranking and [MaxEnt](/MaxEnt) (and SVM) experimentation
    \[incr tsdb()\] (Erik Velldal)

-   Turing Center at UW (Emily Bender)

like to see discussion of:

-   how morphology is handled in the different languages (Tim Baldwin)

-   Whether to propose an ACL SIG on deep linguistic processing (Emily
    Bender)

-   epresentations of discourse status that improve on the current
    def\_q\_rel-style-mess (Emily Bender)

-   Lexical acquisition, esp. for immature grammars (Emily Bender)

-   Pondering the constraint that all noun-relations must have an
    associated quantifier, in light of languages that don't ever (or
    hardly ever) express quantifiers overtly within NPs (Emily Bender)

-   Best practices for documenting grammars (Emily Bender)

-   Inserting pronoun-rels v. leaving unbound indices in pro-drop (Emily
    Bender)

-   snapshot of where the different grammars are at, in terms of lexical
    items, lexical types, etc., but also development of treebank data,
    generation, production of MRSs, compatibility with the Matrix, etc
    (Tim Baldwin)

-   standoff annotation interface standard (Ben Waldron)

-   FSPP (simple preprocessor) module, usage in specific grammars (Ben
    Waldron)

-   LKB/PET compatibility issues (Ben Waldron)

-   large lexica and LexDB (Ben Waldron)

-   multilingual grammar engineering issues (Ben Waldron)

-   morphology module (Ben Waldron)

-   MRS well-formedness conditions (Ben Waldron)

-   MRSs in translation and the prospects for MRS-based interlinguas vs
    MRS-based transfer (Lars Ahrenberg; volunteer)

-   questions/requests that have emerged out of Sara's work on the BiTSE
    grammar, and may be linked to priorities in the development of the
    Matrix, such as empty elements, trigger rules for empty elements,
    and support for lexemes with more than one semantic relation (Lars
    Ahrenberg)

-   messages: what are they good for? (Francis Bond)

-   the status of the HOOK.INDEX in MRS/RMRS (Francis Bond)

-   automated testing (Francis Bond)

-   Matrix plans (when will there be a new release? what will it
    contain?) (Francis Bond)

-   preprocessors (Francis Bond)

-   large lexicons (Francis Bond)

-   Shared configuration between LKB/PET: reducing and documenting the
    globals (Francis Bond)

-   coordination/discussion on SMAF (Ulrich Schaefer)

-   preprocessor implementation and integration (Ulrich Schaefer)

-   PET API: proposal and discussion (Ulrich Schaefer)

-   automated testing (Ulrich Schaefer)

-   grammar interfaces: clear interface for robustness-related grammar
    elements (paths/types/pos-tags/expected tokenization/punctuation
    etc.) e.g. specified in the inline documentation in such a way that
    it could be processed/extracted automatically from grammar sources
    (Ulrich Schaefer)

-   Matrix plans: what's coming next and when? (Valia Kordoni)

-   Semantics: for instance, in Lisbon one proposal in relation to
    semantics was to have a test suite of sentences created, which would
    then be translated into all the languages currently in use in
    DELPH-IN, in order to be able to have a better overview of the
    semantic representations and see whether these could be further used
    in parallel in applications (Valia Kordoni)

-   Morphology: recent developments in LKB; treatment of morphology in
    the other grammars, especially the "newer" ones (Valia Kordoni)

-   context modeling in (R)MRS: anaphora, ... (Anette Frank)

-   interfaces to ontologies (Anette Frank)

-   finer-grained lexical semantics (Anette Frank)

-   design, availability and uses for cross-linguistic evaluation
    resources, particularly semantics-based resources (Laurie Poulson)

-   with the german grammar, ambiguity packing is far less effective
    than for the ERG (or JaCY, for all i know); berthold would like to
    see a richer restrictor mechanism. related to this, in generation he
    cannot combine packing and index filtering correctly, because some
    PVP fronting cases (seemingly) obscure indices too early (Stephan
    Oepen)

-   for the german grammar, chart dependencies are used heavily but the
    current LKB and PET behavior differs. maybe we should try to
    identify an appropriate generalization and implement it (Stephan
    Oepen)

-   both berthold and dan have been interested in modifier attachment
    underspecification for a while; i expect a good solution may need
    support in the processors and new types of MRS post-processing; can
    we set things up for generation from underspecified inputs? (Stephan
    Oepen)

-   how strong is the desire for discontinuous parsing as an option? an
    implementation could actually be straightforward, but what is needed
    in terms of the formalism and processing efficiency? (Stephan Oepen)

-   how do grammarians and developers feel about a limited library of
    relational constraints? would we know how to provide, say, basic
    list and maybe set functionality? (Stephan Oepen)

-   we should review the [ToDo](/ToDo) list(s) from previous meetings
    and make sure we maintain a shared inventory of known issues and
    candidate extensions (Stephan Oepen)

-   encoding of information structure and general discourse-level bits
    of information (Stephan Oepen)

would welcome tutorial on:

-   Heart of Gold (Tim Baldwin, Lars Ahrenberg, Francis Bond
-   Lexical Database (Tim Baldwin, Lars Ahrenberg)
-   \[incr tsdb()\] (Lars Ahrenberg)
-   PET (Lars Ahrenberg)
-   DELPH-IN web demo (Francis Bond)

willing to provide tutorial on:

-   how to define SDL cascades in HoG or general HoG intro or
    'installation party' (Ulrich Schaefer)
