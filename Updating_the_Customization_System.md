**Updating the Customization System**

The Matrix customization system is a web application that presents a
user-linguist with a linguistic-typological questionnaire, and in
response to the answers, creates a LKB-compatible grammar for the
language described. When a developer wishes to make changes to the
customization system, several different parts of the system must all be
updated at the same time in order to keep everything working.

The system is a CGI application written in Python that is stored in the
Matrix CVS repository (in matrix/customize). It's most important files
are:

-   The \[<http://wiki.delph-in.net/moin/matrixdef_File_Syntax>
    matrixdef\] file, which defines both the questionnaire and the list
    of **choices** -- that is, the name space of attributes and their
    ranges of values that are used to store the user's answers to the
    questionnaire.

-   matrix.cgi, a CGI script written in Python. The entry point for the
    customization system.

-   deffile.py

-   choices.py

-   validate.py

-   customize.py

-   tdl.py
