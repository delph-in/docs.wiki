The Lexical Type Database is a web interface for grammars made with the
\[wiki:[LkbTop](LkbTop) LKB\].

This page is a very rough initial introduction.

The Lextype DB, describes lexical types of the grammar and treebank.
Lexical types can be seen as de- tailed parts-of-speech and are the
essence for the two important points just mentioned. Information about a
lexical type that the Lextype DB provides includes its linguistic
characteristics; examples of usage from a treebank; the way it is
implemented in a grammar; and correspon- dences to major computational
dictionaries. It consists of a database management system and a
web-based interface, and is constructed semi- automatically. Currently,
we have applied the Lextype DB to grammars and treebanks of Japanese and
English.

The software was written by [ChikaraHashimoto](ChikaraHashimoto) and
[FrancisBond](FrancisBond), and uses the html output provided by
[StephanOepen](StephanOepen).

The minimal Lexical Type Database offers the following:

-   a web interace to lexical types in a DELPH-IN grammmar, including
    examples from the lexicon.
-   in-line documentation from the tdl file:
    -   human readable name
    -   descirption
    -   example sentences
    -   todo
-   links to treebanks
    -   words and lexcial types in context

Earlier versions of the lexical type database also included links to
external references and other lexicons. We hope to revive them at some
stage.

## Installation

Currently the Lexical Type Database is distirbuted with
\[wiki:[JacyTop](JacyTop) Jacy\], in jacy/utils/ltdb. Downlad Jacy and
take it from there.

### Dependencies

-   LKB (to dump the lexicon and type files)
    -   Allegro common lisp (to compile the patch)
-   Perl
    -   DBD::SQLite
    -   XML::DOM
-   SQLite3
-   Apache (for the web server)
-   nsgmls for validation (package sp)

In ubuntu you can satisfy the dependencies by installin
\[wiki:[LogonInstallation](LogonInstallation) LOGON\] and the following
packages:

    sudo apt-get install libdbd-sqlite3-perl sp libxml-dom-perl apache2

## References

-   Chikara Hashimoto, Francis Bond, and Dan Flickinger (2007)
    -   *\[<http://www2.nict.go.jp/x/x161/en/member/bond/pubs/2007-IWIC-lextypedb.pdf>
        The lextype DB: A web-based framework for collaborative
        multilingual grammar and treebank development\]*. In The First
        International Workshop on Intercultural Collaboration
        (IWIC-2007), pages 44–58, Kyoto.

    Chikara Hashimoto, Francis Bond, and Melanie Siegel (2007)
    -   *\[<http://www2.nict.go.jp/x/x161/en/member/bond/pubs/2007-LRE-lextypedb.pdf>
        Semi-automatic documentation of an implemented linguistic
        grammar augmented with a treebank\]*. Language Resources and
        Evaluation. (Special issue on Asian language technology)

    Chikara Hashimoto, Francis Bond, Takaaki Tanaka, and Melanie
    Siegel (2005)
    -   *\[<http://www2.nict.go.jp/x/x161/en/member/bond/pubs/2005-linc-lextypedb.pdf>
        Integration of a lexical type database with a linguistically
        interpreted corpus\]*. In 6th International Workshop on
        Linguistically Interpreted Corpora (LINC-2005), 31--40, Cheju,
        Korea.

## To Do

-   finish the documentation
    -   add screenshots

    -   document the tag format for the documentation

    -   link to some running Lexical Type Databases (like
        \[<http://wiki.delph-in.net/moin/JacyLexTypes> this\])
