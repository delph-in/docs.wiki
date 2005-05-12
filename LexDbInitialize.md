# HOW TO initialize LexDB

-   Create skeletal LexDB
-   Populate LexDB
-   Set LKB lexicon to LexDB
-   Update LexDB version as necessary

## HOW TO create skeletal LexDB

You must create a new database to hold the LexDB. The LexDB-specific
database structures must then be initialized. For the purpose of these
instructions assume the LexDB will be called erg with field definition
file \~/erg/lexdb.fld (see [LexDbFieldMappings](LexDbFieldMappings)).

-   At shell prompt (M$ Windows users will need Cygwin):

<!-- -->

     $ cd ~/lkb/lexdb
     $ chmod u+x install-lexdb.sh
     $ bash install-lexdb.sh erg ~/erg/lexdb.fld

(Note: The default encoding for the lexical database is UNICODE. To
override this default provide a third argument to the *install-lexdb*
script. Eg. : bash install-lexdb.sh jap \~/jap/lexdb.fld "-E EUC\_JP")

-   Copy field mappings into new LexDB:

<!-- -->

     $ cd ~/erg
     $ psql -U lexdb erg
    Welcome to psql 7.4.7, the PostgreSQL interactive terminal.

    Type:  \copyright for distribution terms
           \h for help with SQL commands
           \? for help on internal slash commands
           \g or terminate with semicolon to execute query
           \q to quit

    erg=> \copy defn from lexdb.dfn
    \.
    erg=> 

-   and view the field mappings in the field **defn** just to make sure:

<!-- -->

    erg=> select * from defn;
     mode | slot  |   field    |               path               |    type
    ------+-------+------------+----------------------------------+-------------
     erg  | id    | name          |                                  | symbol
     erg  | orth  | orthography   |                                  | string-list
     erg  | unifs | alt2key       | (synsem lkeys alt2keyrel pred)   | mixed
     erg  | unifs | altkey        | (synsem lkeys altkeyrel pred)    | mixed
     erg  | unifs | altkeytag     | (synsem lkeys altkeyrel carg)    | string
     erg  | unifs | compkey       | (synsem lkeys --compkey)         | symbol
     erg  | unifs | keyrel        | (synsem lkeys keyrel pred)       | mixed
     erg  | unifs | keytag        | (synsem lkeys keyrel carg)       | string
     erg  | unifs | ocompkey      | (synsem lkeys --ocompkey)        | symbol
     erg  | unifs | orthography   | (stem)                           | string-fs
     erg  | unifs | pronunciation | (synsem phon onset)              | symbol
     erg  | unifs | type          | nil                              | symbol
    (10 rows)

    erg=>

## HOW TO populate LexDB

After performing the above initialization steps you have an empty
database skeleton. This must be populated. Either:

-   Populate LexDB using existing dump files;
-   Convert TDL lexicon file to LexDB dump format, then populate LexDB
    using newly created dump files.

### Populate LexDB using existing dump files

Retrieve the LexDB dump files (lexdb.rev,lexdb.dfn,lexdb.fld) from your
CVS repository.

-   Run the LKB.

-   Load the grammar script file, ensuring LKB lexicon is set to LexDB
    (below).

-   From *LexDB menu* (*Options-&gt;Expand Menu*), select *Merge new
    entries* and choose the lexdb.rev file to load.

(The final step copies the contents of lexdb.rev into the database table
**public.revision**. You can view this table using the tool
[LexDbPgAccess](LexDbPgAccess).)

### Convert TDL lexicon file to LexDB dump format

(Note: generate such a file only for the purpose of **initializing** the
database contents.)

Follow these steps to generate a new .rev file from an existing .tdl
lexicon :

-   Run the LKB.

-   Load the grammar with the existing lexicon.tdl file in normal
    manner.

-   Connect to the skeletal LexDB:
    (lkb::initialize-psql-lexicon :dbname "erg")

-   Evaluate (lkb::export-lexicon) to create LexDB dump files. (You will
    be asked to provide values for certain meta-level database fields.)

A .rev file will then be created in \~/tmp containing the exported
lexicon. Any entries which could not be exported (eg. their structure
could not be fully described using the mapping in the .dfn field mapping
file) will appear in a corresponding .skip file (which can be treated as
a standard TDL lexicon file).

(Note: If the grammar contains more than one lexicon each will be dumped
separately.)

## HOW TO set LKB lexicon to LexDB

The LexDB functions as an alternative to the textual lexicon.tdl file.
The lexical database functionality is configured via the LKB user
parameter \*psql-lexicon-parameters\* (*LKB menu-&gt;Options-&gt;Set
Options*).

Specify the name of the lexical database we will connect to:

   lkb::\*psql-lexicon-parameters\* : ((:db "erg"))

(Note: :user may be specified to force a username different to your
shell login; :port overrides the PGPORT default; :host may specify a
non-local host)

-   Edit the script file to replace call of form

{{{ (read-cached-lex-if-available

-   (list
    -   (lkb-pathname (parent-directory) "lexicon.tdl")

    ))}}}

with the following

{{{ ;; optionally, use a lexical database;

-   ;; to activate the DB set \*psql-lexicon-parameters\* (see
    globals.lsp) (if \*psql-lexicon-parameters\*
    -   (load-psql-lexicon-from-script) (read-cached-lex-if-available
        -   (list
            -   (lkb-pathname (parent-directory) "lexicon.tdl") )))}}}

<!-- -->

-   Load the grammar using modified script file.

## HOW TO update DB structure

From the lexdb directory, load the updated import files. E.g. \[Linux\]

-    $ cd lexdb
         $ psql -f su-setup.sql -U postgres erg
         $ psql -f import.sql -U lexdb erg

(NOTE: existing private schemas will be renamed: eg. schema -&gt;
old\_schema) [BR](/BR) (NOTE: existing data is backed up as
lexdb-temp.BACKUP-BEFORE-LEXDB-UPDATE.\*)
