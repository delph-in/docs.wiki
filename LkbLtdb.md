The ***Linguistic Type Database*** provides some documentation for
grammars made with the [LKB](LkbTop).

The code can be found on github: <https://github.com/fcbond/ltdb>

This page is a very rough initial introduction and is somewhat out of
date, the github is more up to date.

The **Linguistic Type Database** (LTDB, née Lextype DB), describes types
and rules of the grammar with frequency information from the treebank.
Lexical types can be seen as detailed parts-of-speech and are the
essence for the two important points just mentioned. Information about a
lexical type that the LTDB provides includes its linguistic
characteristics; examples of usage from a treebank; the way it is
implemented in a grammar; and correspon- dences to major computational
dictionaries. It consists of a database management system and a
web-based interface, and is constructed semi- automatically. Currently,
we have applied the LTDB to grammars and treebanks of English, Japanese
and Spanish.

The software was written by [ChikaraHashimoto](ChikaraHashimoto) and
[FrancisBond](FrancisBond), and uses the html output provided by
[StephanOepen](StephanOepen).

The minimal Linguistic Type Database offers the following:

-   a web interace to types and rules in a DELPH-IN grammar, including
    examples from the lexicon.
-   in-line documentation from the tdl file:
    -   human readable name
    -   description
    -   example sentences
    -   todo
-   links to treebanks
    -   words, rules and lexical types in context

New in 2014 (coming soon):

-   grammar rules (including number of children (**arity**) and position
    of head (**head**))

-   adds the information from the [grammar
    catalogue](/GrammarCatalogue#GeneratingMetadata)

-   \* you have to have installed the Grammar Catalogue

-   faster cleaner python

-   dependency on [PyDelphin](https://github.com/goodmami/pydelphin)

-   approximate match for type lookup

Earlier versions of the lexical type database also included links to
external references and other lexicons. We hope to revive them at some
stage.

### Sample In Line Documentation

    ; <type val="n_-_c_le">
    ; <description>Intransitive count noun (icn)    
    ; <ex>The dog barked.
    ; <nex>
    ; <todo>
    ; </type>
    n_-_c_le := n_intr_lex_entry.

    ; <type val="case-p-lex-np-kara">
    ; <name-ja>承名詞受身主格助詞
    ; <description>名詞の直後について、受身文の主格（実際にその行為を行うもの）を表す助詞「から」。
    ; <ex>子供 が 親 から たしなめ られる
    ; <nex>友人 から 自転車 を 買う
    ; <todo>(07-03-30)間接受身でも使えるようにすべき。(lkb::do-parse-tty "親戚 から 怒ら れる")
    ; (07-03-30)「〜」はこのtypeでよいのか？（格として取ることがないため）
    ; (07-03-30)postp-lexの後につくtypeも必要。(lkb::do-parse-tty "子供 が 親 とか から たしなめ られる")
    ; </type>
    case-p-lex-np-kara := case-p-lex-np &
                            [SYNSEM.LOCAL.CAT.HEAD.CASE kara-case].

## Installation

Currently the Lexical Type Database is distributed with the
[LKB](LkbTop), in lkb/src/ltdb. There is a README file that describes
how to build the database. In summary:

    ./make-ltdb.bash --grm GRAMMAR

E.g.

    ./make-ltdb.bash --grm jacy

If you have any gold treebanks

    ./make-trees.bash --grm GRAMMAR

(slow if you have a lot of trees, needs a fair bit of memory)

**Note:** if the current grammar version is very different to that used
to make the treebanks, many trees will not be exported.

Everything is installed to \~/public\_html/GRAMMAR\_VERSION

### Dependencies

-   LKB (to dump the lexicon and type files)
-   Perl
    -   DBD::SQLite
    -   XML::DOM
-   SQLite3
-   Apache (for the web server)
-   nsgmls for validation (package sp)

In ubuntu you can satisfy the dependencies by installing
[LOGON](LogonInstallation) and the following packages:

    sudo apt-get install libdbd-sqlite3-perl sp libxml-dom-perl apache2

To enable CGI in user directories, add the following lines to the
appropriate Apache configuration file. That could be
/etc/apache2/httpd.conf, or more correctly, the appropriate file in
/etc/apache2/site-enabled/.

    <Directory /home/*/public_html/cgi-bin/>
       Options ExecCGI
       SetHandler cgi-script
    </Directory>

## References

-   Chikara Hashimoto, Francis Bond, and Dan Flickinger (2007)
    -   *[The lextype DB: A web-based framework for collaborative
        multilingual grammar and treebank
        development](http://www2.nict.go.jp/x/x161/en/member/bond/pubs/2007-IWIC-lextypedb.pdf)*.
        In The First International Workshop on Intercultural
        Collaboration (IWIC-2007), pages 44–58, Kyoto.

    Chikara Hashimoto, Francis Bond, and Melanie Siegel (2007)
    -   *[Semi-automatic documentation of an implemented linguistic
        grammar augmented with a
        treebank](http://www2.nict.go.jp/x/x161/en/member/bond/pubs/2007-LRE-lextypedb.pdf)*.
        Language Resources and Evaluation. (Special issue on Asian
        language technology)

    Chikara Hashimoto, Francis Bond, Takaaki Tanaka, and Melanie
    Siegel (2005)
    -   *[Integration of a lexical type database with a linguistically
        interpreted
        corpus](http://www2.nict.go.jp/x/x161/en/member/bond/pubs/2005-linc-lextypedb.pdf)*.
        In 6th International Workshop on Linguistically Interpreted
        Corpora (LINC-2005), 31--40, Cheju, Korea.

## To Do

-   finish the documentation
    -   add screenshots

    -   link to some running Lexical Type Databases (like
        [this](http://wiki.delph-in.net/moin/JacyLexTypes))

    -   include the [FieldMappings](FieldMappings) page?
-   index all rules not just lexical rules, and allow them to be looked
    up.
-   warn if grammar version and treebank version differ
