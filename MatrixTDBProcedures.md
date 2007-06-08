MatrixTDB is the regression test facility for the Grammar Matrix and the
Matrix customization system. It allows us to create gold standard tsdb++
profiles on demand for language types defined in choices files.

Matrix developers should update MatrixTDB as follows:

-   Determine the harvester strings you'll need to illustrate your
    library.

-   Determine the semantically neutral variants your library allows for
    each harvester string, at the level of bags of words. For example,
    the basic lexical library allows for case-marking adpositions. So
    p-nom can be added to any string with an overt subject to get a
    semantically equivalent string, provided p-nom is in the right
    place.

-   update customize/sql\_profiles/stringmods.py to reflect the
    modifications.

-   Create a harvester grammar to process you harvester strings with.
    Save the choices file from that grammar.

-   Create a file listing the harvester strings and their mrs\_tags (see
    customize/sql\_profiles/harv\_str/harv\_mrs\_1 for an example).

-   Create a file with just the harvester strings.

-   Start the LKB and tsdb++

-   Load the harvester grammar in to the LKB.

-   In tsdb++ to File &gt; Import &gt; Test items to import the
    harvester strings.

-   Make sure tsdb++ is set to write the mrs field.

-   Process the items you imported with your grammar.

-   The resulting profile will be your source\_profile.

-   Next, run customize/sql\_profiles/import\_from\_itsdb.py with your
    source\_profile, choices file and harv\_mrs file as arguments.

-   Get the resulting osp\_id

-   Then run customize/sql\_profiles/add\_permutes.py and give it the
    osp\_id

-   Update the universal and specific filters in u\_filters.py and
    s\_filters.py

-   Run run\_u\_filters.py

-   Run the SQL query that separates the universally ungrammatical from
    universally grammatical results.

-   Run run\_specific\_filters.py

At this point, MatrixTDB is up to date. We can also use
import\_from\_tsdb.py to update the mrss we want to have corresponding
to particular mrs\_tags.

To export a profile corresopnding to a given choices file:

-   \_FIX\_ME\_ instructions here.

TODO:

-   Work out how to run filters recursively for coordination et al
-   Update filters for coordination
-   Update filters for inflection version of question particles
