# Background: Technology Survey

# (1) Middleware and Infrastructures

## WebLicht

[WebLicht](http://weblicht.sfs.uni-tuebingen.de/weblichtwiki/index.php/Main_Page)
is the [Clarin-D](http://de.clarin.eu/en/) online framework for text
processing. The application controls the chaining of tools
("[WebLicht](/WebLicht) services", e.g. tokenizers, taggers, parsers,
NERs and so on) via configuration and data storage files in the [TCF
format](http://weblicht.sfs.uni-tuebingen.de/weblichtwiki/index.php/The_TCF_Format).

-   A tutorial for building simple [WebLicht](/WebLicht) services using
    Java and Netbeans is available
    [here](http://weblicht.sfs.uni-tuebingen.de/weblichtwiki/index.php/Creating_a_Webservice).

-   The web-application can certainly serve as a good starting point for
    Clarino, both in terms of architecture -- client/server setup,
    document I/O, etc. -- and GUI
    ([overview](http://weblicht.sfs.uni-tuebingen.de/weblichtwiki/index.php/Annotation_Viewer)).

## Apache UIMA

Open source framework for text processing, notably used in last year's
NLP celebrity Watson.

-   Allows for the construction of "analysis engines", pipelines defined
    by a configuration that organizes the flow of "CAS objects" (UIMA's
    equivalent of [WebLicht](/WebLicht)'s TCF storage files) through
    "annotators" (NLP tools). The framework allows for external tools to
    be wrapped within annotators.

-   Relatively straightforward setup guide for Eclipse
    [here](http://uima.apache.org/d/uimaj-2.4.0/overview_and_setup.html#ugr.ovv.eclipse_setup),
    part of a larger introduction to the system. The learning curve
    seems pretty steep.

## Action Framework

The object-oriented design pattern used for (large scale) content
processing at cXense. Perhaps Aleksander could hold a seminar / tutorial
/ workshop?

## Bioportal

UiO's [Bioportal](http://www.bioportal.uio.no/) is a web-based interface
to run large scale phylogenomic analysis-jobs on the Abel cluster. A
possible approach for Clarino development is using Bioportal as a
starting point, since it is developed and maintained by USIT.

# (2) Relevant Processing Technologies

-   Oslo-Bergen Tagger

-   DELPH-IN toolchain (for English; possibly other languages later on)

-   [ParGram](/ParGram) toolchain (for Norwegian, from UiB; possibly
    other languages later on)

-   HFST and CCG toolchain (for Sami; from UiT)
