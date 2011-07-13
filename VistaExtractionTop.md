# Propbank/Treebank extraction

The **lkb2standard** tool extracts the constituency representation of
the parse tree.

## Getting and running the tool

You may download the tool
\[<http://nlx-server.di.fc.ul.pt/~jsilva/lkb2standard_release.tar.gz>
here\].

The following libraries are required:

common  
Helper functions for handling the tsdb exported files. This is included
in the download.

tregex  
For searching/manipulating trees. You may find it
\[<http://nlp.stanford.edu/software/tregex.shtml> here\].

jargs  
Command line handling. You may find it \[<http://jargs.sourceforge.net>
here\].

To run the tool, use the following command line:

    java \
     -cp /path/to/src:/path/to/libraries/* \
     pt.ul.fc.di.nlx.lkb2standard.Simplifier \
     -c <CONFIGFILE> -v <VERSION>

Output to stdout, unless the OUTPUT field in the configuration file is
defined.

## Additional comments

The tool needs to find a variety of data. The relevant paths are defined
in the configuration file. These paths are closely tied to the way our
repository is organized, but they can be redefined/overridden in the
configuration file. The VERSION number (provided through the command
line above) is used when piecing together the path in order to select
specific versions of the dataset.

The most important fields in the configuration file are:

ADJUDICATION  
The directory that contain the test suite subdirectories which, in turn,
store the .gz files (one per sentence) with the exported data.

CINTIL  
In the repository there is a directory that contains a subdirectory for
each test suite. Each of these subdirectories contains, among many other
files, the items.txt file, which stores an annotated version of all the
sentences in that test suite.

LEXICON  
The file containing the lexicon of the grammar (.tdl format).

The **SSTREEB** and **SUITEGZ** fields are Java regular expressions that
can be used to run the tool over just a subset of test suites and .gz
files.

## Further additional comments

Though I'd love it if this tool was found to be immediately useful to
everyone, I'm aware that, as development progressed and the tool became
more complex, it also became more dependent on specific details of our
grammar (e.g. particular derivation rules and category names). I think
that this is inevitable, but perhaps the tool can still be of use for
those wanting to tackle a similar task.

More specifically, things may go wrong when applying directly these
tools to data from other grammars given this tool has some hard-coded
references to:

-   In exported files: names of grammar rules and tags of the tag set
    specific of our grammar
-   In the lexicon: specific lexical type of our grammar
-   In annotated sentences: reference to specific Portuguese lexical
    items and specificities of our grammar input internal format

## Extra further additional comments

If you need to reference this work, please use the following citation:

-   Branco, António, Francisco Costa, João Silva, Sara Silveira, Sérgio
    Castro, Mariana Avelãs, Clara Pinto and João Graça, 2010,
    \[<http://www.di.fc.ul.pt/~ahb/Brancoetal2010.pdf> Developing a Deep
    Linguistic Databank Supporting a Collection of Treebanks: the CINTIL
    [DeepGramBank](/DeepGramBank)\], In Proceedings of LREC 2010 - The
    7th International Conference on Language Resources and Evaluation.
    La Valleta, Malta, May 19-21, 2010.

To check the design options of such constituency view, you may find
useful the following handbook:

-   Branco, António, João Silva, Francisco Costa and Sérgio Castro,
    2011,
    \[<http://semanticshare.di.fc.ul.pt/publications/BrancoSilvaCostaCastro2011.pdf>
    CINTIL [TreeBank](/TreeBank) Handbook: Design options for the
    representation of syntactic constituency\], University of Lisbon,
    Faculty of Sciences, Department of Informatics.

To see examples of constituency representation extracted with this tool
and how a treebank extracted with its help looks like, you may want to
check the online search service over our CINTIL-Treebank, which is found
\[<http://lxcenter.di.fc.ul.pt/services/en/LXServicesSearcher.html>
here\].
