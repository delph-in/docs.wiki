# Overview

In order to select the most effective method of text extract and
parameterize text correction, it is relevant to distinguish the various
ways in which the PDF documents in the NORA collection were produced,
e.g. use of LaTeX, vs. M$ Word, vs. other word processing tools. In the
LaTeX world, for example, it may matter which specific approach was used
to output PDF, e.g. latex plus dvips plus ps2pdf, vs. pdflatex, vs.
integrated tools like MiKTeX. Likewise, when using Word, results may
vary according to which specific software version was used, or depending
on whether Adobe Distiller or another tool for PDF creation was applied.
When it comes to font choices and character encodings, it might also
turn out that more basic properties of the original environment used for
PDF creation are relevant, e.g. the choice of operating system (Linux
vs. Windows, say) and default locale settings.

Presumably many dozens or hundreds of distinct software environments
were at play in the production of the NORA PDF files, and hopefully most
of this variation will be irrelevant for the WeScience<sub>0</sub>
effort. Furthermore, only quite limited information about the original
environment is recorded in the PDF files, hence it may at times be
impossible to give exact answers to the dimensions of variation listed
above. However, we need to find out what information about the
production process actually *is* available in PDF files, and we will
need a simple tool to inspect PDF meta information and extract relevant
parameters. It is possible that some of the text extraction tools for
PDF (see the [NoraExtraction](NoraExtraction) page) can be put to use in
this task too.

# Preliminary Notes

A report on observations in the extraction of PDF documents can be
downloaded here:
\[<http://folk.uio.no/gisley/wescience0/ola-duokonvnot1.pdf>\]

# Metadata Survey

"Producer/Creator" fields from circa 3056 documents:
\[<http://heim.ifi.uio.no/olasba/nora/metadata-sort1.txt>\]

grep -i word metadata-sort1.txt \| wc -l    yields 1784 entries where
Word was involved in some way. The occurrences of "tex" work out to 259.

A rough survey of this metadata was not obviously helpful. There's a
great variety of different versions, and significant differences just
among, e.g., the four documents produced with MiKTeX -- the great
versatility of TeX may actually work against us, and the large
percentage of documents from Word may actually make things easier.

# Pathological Documents

Documents that are impaired or unreadable due to unconventional font
encoding:

-   \#70059 (Bendiksen 2008) - TeX, AFPL Ghostscript 6.50
-   \#78191 (Ulvestad 2008) - GPL Ghostscript SVN PRE-RELEASE 8.61

In both of these cases, other documents with an identical creator field
did not have these problems.
