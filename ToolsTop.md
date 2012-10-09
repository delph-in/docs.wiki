# Overview

This page contains links to various scripts, libraries and packages that
people have written to make it easier to work with various DELPH-IN
systems and grammars. If you have a tool that you use regularly with the
DELPH-IN systems and think might be worth sharing, list it here.

-   [Delphin::FSPP](http://dridan.com/research/software.html#FSPP)
    ([RebeccaDridan](RebeccaDridan))

    -   A Perl module that emulates the LISP finite state tokenisation
        mechanism used in LKB and PET. Useful if you need a richer
        annotation format than string, but still want the tokenisation
        that the grammars expect. Includes example scripts showing how
        to merge this tokenisation with that from a POS tagger. It is
        documented fairly clearly I think, but I can also answer queries
        by email if something is unclear.

-   [Egad](EgadTop) ([MichaelGoodman](MichaelGoodman))

    -   Error mining and grammar analysis through generation results.

-   [Ruby delphin gem](http://rubyforge.org/projects/delphin)
    ([BillMcNeill](BillMcNeill))

    -   A [Ruby](http://www.ruby-lang.org) package for working with
        DELPH-IN data and tools

-   [PyPES](http://www.semantilog.org/pypes.html)
    ([RichardBergmair](RichardBergmair))

    -   Python library for scoping, first-order rewriting, and logical
        inference

-   \[[DelphinTools](DelphinTools)\]

    -   Tools for automatically efficiently running LOGON to create
        appropriate MRSs: source language, transfer, target language,
        variational.

-   [Lexical Type Database](LkbLtdb)

    -   A web interface for grammars made with the LKB that allows easy
        access to inline documentation and minimal corpus search.

-   ["Agree" grammar engineering environment](AgreeTop)
    ([GlennSlayden](GlennSlayden))

    -   A project to develop a new grammar engineering environment for
        working with DELPH-IN style TDL grammars.

-   [train\_gm.tar.gz](http://coli.uni-saarland.de/~bcramer/train_gm.tar.gz)
    ([BartCramer](BartCramer))

    -   Python script to train a generative model from a tsdb treebank.
        Upon request, I can send a script for [MaxEnt](/MaxEnt) training
        as well.

-   [Vista extraction](VistaExtractionTop) ([JoaoSilva](JoaoSilva))

    -   Tool for extracting vistas from the files exported by the
        grammar. Vistas are grammatical representations that collect
        only a part of the linguistic information encoded in the
        fully-fledged hpsg grammatical representation.

-   [gDelta](GDeltaTop) ([NedLetcher](NedLetcher))

    -   Tool for comparing parser output from two different states of a
        grammar.
