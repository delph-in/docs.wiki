**matrixdef File Syntax**

The file matrixdef defines the Matrix customization web interface,
specifically the form fields that appear, their possible values, and the
HTML surrounding and formatting them. It currently allows for sections,
labels, check boxes, radio buttons, and text fields, and is broken up
into sections, each of which corresponds to a different sub-page of our
multi-page questionnaire.

The file consists of a series of form-field declarations, separated by
blank lines. The syntax of a form-field definition in matrixdef is as
follows:

Keyword Variable-Name "Friendly-Name" \["HTML-before" "HTML-after" \[Width\]\]

-   Keyword is one of { Section, Label, Check, Radio, Text, TextArea  }

-   Variable is the name of the form field, consisting of alphanumeric
    characters, \_, and -. Generally, variable names should consist of
    English words or abbreviations separated by -; in the future the \_
    character will be used to separate iterated sections of variable
    names. Thus, variable names are described the the following regular
    expression: (\[-a-zA-Z\]+\[0-9\]+\_)\*\[-a-zA-Z\]+

-   Friendly-Name is an English-language name for the form field that
    will appear in the main page of the questionnaire

-   HTML-before is the HTML that will appear before the form field

-   HTML-after is the HTML that will appear after the form field

-   Width is the width, in characters, of a text field

The last three parts of a form field definition are irrelevant for
keywords Section and Label, and the last, Width, is only relevant only
the Text keyword. Irrelevant parts of a definition are ignored.

Radio buttons have additional syntax associated with them. Whereas the
other form field definitions consist of single lines separated by blank
lines, radio button definitions consist of multiple lines: the first
defines the name of the radio button group and the subsequent lines
define the radio buttons and the values associated with them. A sample
radio button definition appears below:

-   Radio neg-infl-type "Negative inflection type" "On: " ""[BR](/BR)

-   aux "Auxiliaries only" "" "auxiliaries only "[BR](/BR)

-   main "Main verbs only" "" "main verbs only "[BR](/BR)

-   aux-main "Main or auxiliary verbs" "" "any finite verb (main or
    auxiliary)&lt;br&gt;"[BR](/BR)

Notice that the radio button lines have a keyword of ".". This is a
placeholder that keeps the number of parts in all definitions
consistent. The definition above produces the following HTML:

-   On: [BR](/BR) &lt;input type="radio" name="neg-infl-type"
    value="aux"&gt;auxiliaries only [BR](/BR) &lt;input type="radio"
    name="neg-infl-type" value="main"&gt;main verbs only [BR](/BR)
    &lt;input type="radio" name="neg-infl-type" value="aux-main"&gt;any
    finite verb (main or auxiliary)&lt;br&gt;[BR](/BR)

Select (which creates drop-downs) may also have additional syntax. A
'select' line may be followed by one or more lines specifying the values
in the drop-down. These values can be defined overtly as radio button
values are defined above. Alternatively, or in addition, select lines
may be followed by a 'fill' statement that can take zero or more
arguments, e.g., fillregex p=number\[0-9\]+\_name n=1, where the
arguments in this example are p=pattern and n=1. Possible arguments are
defined in deffile.py.
