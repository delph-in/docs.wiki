# Documentation for the Grammar Matrix Customization Number Library

# Introduction

This document presents background information on the number library of
the Grammar Matrix Customization System (Bender et al., 2002; Bender and
Flickinger, 2005; Bender et al., 2010). General instructions on using
the questionnaire can be found
[here](http://moin.delph-in.net/MatrixDocTop).

# Options

-   <span class="small">\[ This documentation is under construction.
    When it is more complete, this section should describe the effects
    of the various options provided in this library in terms of the
    behavior of the grammar. It is also a good place for tips on how to
    get the most from the library. \]</span>

The number library allows the user to specify the range of values for
the feature NUMBER that will be available elsewhere in the customization
system (especially the Lexicon and Morphology pages) and in the
resulting grammar.

On the [number
page](http://www.delph-in.net/matrix/customize/matrix.cgi?subpage=number)
in Matrix Customization you are asked to describe the number hierarchy
in your language. The complexity of number hierarchy varies for
languages. The number of values that you can enter for number names and
their supertypes in questionnaire is unlimited.

Using dropdown menu, you will add numbers and their supertypes as
applicable to your language. Unlike gender, in terms of filling out the
questionnaire for Grammar Matrix, you need to represent number hierarchy
in grammar even if it is not expressed grammatically through agreement.
The reason for that is a very consistent semantic representation of
number, which needs to be reflected. An example of a language with the
lack of agreement in number between nominals and other parts of speech
is Japanese. Despite the lack of agreement, both singular and plural
numbers should be present in customization system, otherwise the
sentences with nominals differing in number would be treated as the same
semantically.

Some of the possibilities of the number values are: **singular** (one
entity), **dual** (two entities), **trial** (three entities),
**quadral** (four entities), **paucal** (a few entities), **plural**
(multiple entities), **general** (unspecified number of entities), with
some further subdivisions for paucal and plural numbers.

Below are examples of options chosen for two languages with different
number hierarchies:

(1). Russian language with two numbers (singular and plural):

-   |            |               |
    |------------|---------------|
    | **Number** | **Supertype** |
    | Singular   | number        |
    | Plural     | number        |

(2). Slovene

-   |            |               |
    |------------|---------------|
    | **Gender** | **Supertype** |
    | Singular   | number        |
    | Dual       | number        |
    | Plural     | number        |

For more information on how to use the questionnaire to define values
for number feature in your language, please refer to the
[number](http://www.delph-in.net/matrix/customize/matrix.cgi?subpage=number)
page in Matrix Customization.

For more information on the implementation of number in Grammar Matrix
please refer to the next section Analyses.

# Analyses

Your starter grammar uses feature NUMBER, the values of which are based
on the choices you made on the number customization page. Note that like
gender, NUMBER is a feature of the nominal INDEX. Making NUMBER a
feature of semantic INDEX instead of syntactic HEAD allows for correct
semantic representation of number in your grammar and avoiding ambiguity
during generation.

By allowing user to input values for number names for a particular
language (instead of applying some form of a universal number hierarchy
to all starter grammars) Matrix customization system solves the problem
with representing languages with facultative number systems, in which
number optionality is present (for example, Bayso or American Sign
languages).

The analyses implemented in the number library are described in
[Drellishak
2009](http://depts.washington.edu/uwcl/matrix/sfd/Drellishak%20-%20Widespread%20but%20Not%20Universal.pdf),
Section 5.3.

NUMBER is a feature often involved in agreement phenomena. These are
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
