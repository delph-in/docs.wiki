# Cross-Domain Experimentation and Parser Adaptation

Main topics of this discussion:

-   characterize domain/genre
-   error analysis
-   grammar adaptation
-   model adaptation

Domain and genre adaptation of PET parser is required.

First of all, the clear definition of the terms domain and genre should
be formulated. The next question is which part of the parser to adapt:
statistical elements or the grammar?

There is a related work about supertagging. However in the current
implementation the supertagger is not used for disambiguation.
Disambiguation or possibly pre-processing can help in adaptation. Can
supertagger contribute to accuracy? Currently we only produce pruning of
the lexical types and lexical rules (for tractability). Gold-standard
übertags could massively reduce ambiguity.

It is necessary to look at the errors on the in- and out-of-domain data
separately and find out whether we have problems related to the lexical
level or to the constructions.

Related work: ØVRELID and SKJÆRHOLT (2012) looked at clustering (Brown
clusters) for Web Data. Quatify the distinction between genre and
domain. Another relevant research is reported in ["Large-Scale Syntactic
Processing: Parsing the Web" 2009 JHU CLSP
Workshop](http://www.cl.cam.ac.uk/~ah433/jhu09.pdf). How to define how
different the domains are and the styles are? Plank and van Noord (2011)
talk about typical words for particular domains.

Supertagger and ubertagger could probably be elaborated to achieve
higher accuracy. E.g. improvements could be introduced for unknown words
handling (now unknown words are assigned a generic label). We could use
some more elaborate model for unknown words. Domain and genre may
require different types of adaptations.

Candidate types of adaptation:

-   Grammar adaptation (e.g. in Foster's work about adaptation to
    football

Tim lexi on lexical normalization trying to edit the text

-   pre-processing (we must keep the raw text)

In some cases grammar adaptation and preprocessing are close to each
other and it does not matter where to make the change. For example,
"because" = "coz" - first to change it in the text or to add "coz" to
the lexicon. Current ERG version already contains "coz" lexical item. If
the "Coz" is capitalized, the grammar thinks it is either unknown word
or a generic entity (unknown word), so we get more possible analyses and
then the statistical ranker decides which tree to choose.

Candidate statistical modules for adaptation:

-   PoS-tagger
-   ubertagger
-   dependency parser (for pruning the search space of HPSG parser)
-   parse ranker
