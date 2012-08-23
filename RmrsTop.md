# Overview

The MRS and RMRS representation languages are designed for compositional
semantics. These pages are primarily intended to cover aspects of the
implemented MRS and RMRS support in the LKB and other DELPHIN tools, as
well as the use of RMRS with shallow processors.

These pages are very much under development: additions would be welcome.

RMRS predicates are decorated with the start and end points of the input
text they correspond to ([RmrsSpan](RmrsSpan)). This makes it easier to
link RMRS to other annotations, including RMRS from different sources.

-   [Design](RmrsDesign): Some discussion of topics related to (R)MRS.

-   [RmrsPos](RmrsPos): RMRS defines a list of coarse POS distinctions.

-   [RmrsParaphrasing](RmrsParaphrasing): A discussion of how to
    paraphrase using (R)MRS.

-   [RmrsModel](RmrsModel): A discussion of the Model Theory of (R)MRS.

-   [RmrsDistributional](RmrsDistributional): A discussion of
    distributional techniques.

-   [SEMI-I](RmrsSemi): The SEMantic-Interface.

-   [VPM](RmrsVpm): Variable Property Mapping (between the TFS and MRS
    universes).

-   [EDS](RmrsEds): Variable-Free Elementary Dependency Structures.

-   [DMRS](RmrsDmrs): Dependencies which may be interconverted with MRS.

And some [Frequently Asked Questions](RmrsFaq).

For computing equivalence (i.e. isomorphism) of two MRSs (note, not
accounting for RMRS), please see [MrsIsomorphism](MrsIsomorphism).

Some introductory slides for MRS:

-   Yi's grammar engineering course
    [slides](http://www.coli.uni-saarland.de/~yzhang/ge-ss08/lecture-05.pdf)

-   Valia and Markus's [slides](http://www.let.rug.nl/egg/mrs.pdf) from
    an [ESSLLI 2004 course](http://www.let.rug.nl/egg/esslli04.php3) in
    Nancy

-   Kostadin Cholakov's
    [slides](http://www.coli.uni-saarland.de/~kordoni/courses/ss07/mrs_presentation.pdf)
