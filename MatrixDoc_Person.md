# Documentation for the Grammar Matrix Customization Person Library

# Introduction

This document explains how to fill out the
[person](http://www.delph-in.net/matrix/customize/matrix.cgi?subpage=person)
page of the Grammar Matrix Customization questionnaire and presents
background information on the person library of the Grammar Matrix
Customization System (Bender et al., 2002; Bender and Flickinger, 2005;
Bender et al., 2010). General instructions on using the questionnaire
can be found [here](http://moin.delph-in.net/MatrixDocTop).

# Options

The person library allows the user to specify the range of values for
the feature PERSON (or PERNUM) that will be available elsewhere in the
customization system and in the resulting grammar.

In the first section of the
[person](http://www.delph-in.net/matrix/customize/matrix.cgi?subpage=person)
page in Matrix Customization questionnaire please define the person
values existing in your language. The possible person values existing in
a language are: ***first*** (referring to the speaker), ***second***
(the person spoken to), ***third*** (everybody else), and ***fourth***
person (its definition varies from language to language). You are
provided with several choices: (1) **None**, (2) **First, second, and
third**, (3) **First, second, third, and fourth**, (4) **First and
non-first**, (5) **Second and non-second**, (6) **Third and non-third**.
Using this menu, please choose the option that best describes the person
system in your language. Please note that in terms of filling out the
Grammar Matrix questionnaire, we are dealing with person, like with
gender, only insofar as it is expressed grammatically, i.e. through some
form of agreement. If your language does not express person
grammatically through agreement, please choose the option "None".

In the next section on this questionnaire page please define the person
hierarchy in your language, represented by absence/presence of subtypes
of the first person. Depending on your answers in this section, your
grammar will use either the feature PERSON or PERNUM (more details in
section Analyses below). If your language does not distinguish subtypes
for the first person, please select "**none**" in this section and move
to the next page of the questionnaire. If your language has different
forms for the first person, please select options "**inclusive and
exclusive**" or "**other**." English is an example of such a language,
which has two distinct forms for the first person of the verb ***to
be***, i.e. 1sg ***am*** and 1pl ***are*** and therefore requires
creation of subtypes for first person.

For more analysis and implementation of the person hierarchy in your
language please refer to the Analyses section below.

# Analyses

Depending on the choices you make on the
[person](http://www.delph-in.net/matrix/customize/matrix.cgi?subpage=person)
page in Matrix Customization, your starter grammar will either use the
feature PERSON or PERNUM. If your language has a distinct form for each
person and number combination and does not have subtypes for first
person, then your grammar will use the feature PERSON. If your language
is inclusive/exclusive or minimal/augmented and has subtypes for first
person for some values of the NUMBER feature, then your grammar will use
the feature PERNUM instead, in order to account for the merged person
hierarchy.

If your grammar uses feature PERNUM, you will be able to define its
values later in the questionnaire on the [Other
Features](http://www.delph-in.net/matrix/customize/matrix.cgi?subpage=other-features)
page.

For example, English grammar requires the feature PERNUM (with subtypes
**1sg**, **3sg**, and **non1sg**), in order to avoid double parses for a
sentence "You walk the dog", which would be parsed as "You.SG walk the
dog" and "You.PL walk the dog," if a separate PERSON and NUMBER features
were to be used. If a merged feature PERNUM is applied instead, this
sentence would be analyzed as "You.[Non1Sg](/Non1Sg) walk the dog,"
therefore eliminating spurious ambiguity.

Note that like GENDER and NUMBER, PERSON is a feature of the nominal
INDEX. Making PERSON a feature of semantic INDEX instead of syntactic
HEAD allows for correct semantic representation of person in your
grammar and avoiding ambiguity during generation.

The values you assign to PERSON feature will be available to use later
in the customization system, especially the Morphology and Lexicon
pages. The answers you provide on this page will determine the values
available on the Lexicon page for the PERSON feature. PERSON will also
appear as one of the features of the lexical rule types on Morphology
page.

The choices you make on the person customization page, will also affect
the lexical types (your\_language\_name.tdl file), lexical rules
(lrules.tdl file), and inflectional rules (irules.tdl file).

The analyses implemented in the person library are described in
[Drellishak
2009](http://depts.washington.edu/uwcl/matrix/sfd/Drellishak%20-%20Widespread%20but%20Not%20Universal.pdf),
Section 5.3.

PERSON is a feature often involved in agreement phenomena. These are
handled through the lexicon and morphology libraries. The analyses of
agreement implemented in the Grammar Matrix are described in [Drellishak
2009](http://depts.washington.edu/uwcl/matrix/sfd/Drellishak%20-%20Widespread%20but%20Not%20Universal.pdf),
Section 5.2.

# Upcoming Work

-   <span class="small">\[ This documentation is under construction.
    When it is more complete, this section should describe any
    modifications to or enhancements of this library that are either in
    progress or planned. \]</span>

# References

Drellishak, Scott. 2009. [Widespread but Not Universal: Improving the
Typological Coverage of the Grammar
Matrix](http://depts.washington.edu/uwcl/matrix/sfd/Drellishak%20-%20Widespread%20but%20Not%20Universal.pdf).
PhD thesis, University of Washington.
