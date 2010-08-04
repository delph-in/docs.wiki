# Page Status

This page presents user-supplied information, hence may be inaccurate in
some details, or not necessarily reflect use patterns anticipated by the
[itsdb](/itsdb) developers. This page was initiated by
[FrancisBond](FrancisBond); please feel free to make additions or
corrections as you see fit. However, before revising this page, one
should be reasonably confident of the information given being correct.

# Overview

Information here describes the syntax-based discriminants. This mode can
be chosen as follows:

    (setf lkb::*tree-discriminants-mode* :classic)

The default discriminant mode is :classic, but in the LOGON distribution
it defaults to :modern. This is to enable discriminant-based MRS
comparison, which is also applicable to parsers other than the LKB or
PET (e.g. when using MRS-enabled XLE grammars).

-   [/ItsdbAnnotation](ItsdbTreebanking_ItsdbAnnotation)

    -   Selecting and rejecting parses

-   [/ItsdbUpdating](ItsdbTreebanking_ItsdbUpdating)

    -   Automatic and Interactive updating to a new grammar

-   [/ItsdbExporting](ItsdbTreebanking_ItsdbExporting)

    -   Exporting data from treebanks, as trees, (R)MRSs, dependencies
        and so on

-   [/ItsdbModeling](ItsdbTreebanking_ItsdbModeling)

    -   Creating and scoring stochastic models
