# Documentation for the Grammar Matrix Customization Direct-Inverse Library

-   <span class="small">\[ This documentation is under construction.
    \]</span>

# Introduction

This document explains how to fill out the
[Direct-inverse](http://www.delph-in.net/matrix/customize/matrix.cgi?subpage=direct-inverse)
page of the Grammar Matrix Customization questionnaire and presents
background information on the direct-inverse library of the Grammar
Matrix Customization System (Bender et al., 2002; Bender and Flickinger,
2005; Bender et al., 2010). General instructions on using the
questionnaire can be found
[here](/MatrixDocTop#General_instructions_on_how_to_use_the_questionnaire).

# Citing the Direct-inverse Library

The standard reference for the Direct-inverse Library and its
implementations is [Drellishak
2009](http://depts.washington.edu/uwcl/matrix/sfd/Drellishak%20-%20Widespread%20but%20Not%20Universal.pdf).
The full reference and .bib entry can be found
[here](/MatrixDoc/DirectInverse#References).

# Options

The direct-inverse library allows users to define the scale used to
determine direct-inverse marking in languages with this phenomenon.
Please note that this page is optional -- leaving it blank will result
in a grammar without direct-inverse marking.

In some languages, referred to as **direct-inverse** languages, marking
of verbal arguments depends on grammatical scale (sometimes also
referred to as *hierarchy*) that ranks agent and patient in terms of how
natural they are in the role of agent. If in a given sentence an agent
ranks higher than the patient, the clause is considered to be
**direct**. If patient ranks higher than the agent, the clause is
considered to be **inverse**. Depending on the ranking, appropriate
direct-inverse marking occurs through different verb forms, different
cases on argument NPs, or both. The scales (hierarchies) vary for
different languages, as well as does the marking used to express it.

The Grammar Matrix Customization system covers only one type of
inverses, i.e. pronominal or morphological inverses. The other type of
inverses, i.e. word order inverses, is not yet covered by Grammar Matrix
customization system (for more information please refer to the [Upcoming
Work](/MatrixDoc/DirectInverse#Upcoming_Work) section.

If your language is not a direct-inverse language, please skip this
section entirely and move on to the next page [Tense, Aspect, and
Mood](http://www.delph-in.net/matrix/customize/matrix.cgi?subpage=tense-aspect-mood).

If your language is a **direct-inverse** language, you can add the
features that define the direct-inverse scale on the
[Direct-inverse](http://www.delph-in.net/matrix/customize/matrix.cgi?subpage=direct-inverse)
page of the Grammar Matrix Customization questionnaire. As instructed on
the questionnaire, you should enter the scale in order from the highest
to the lowest.

Once the scale is defined, it can be used on the
[Morphology](http://www.delph-in.net/matrix/customize/matrix.cgi?subpage=morphology)
page to create the appropriate lexical rules.

= Motivation =

The new library was added to provide support for the verb and verbal
argument marking that is sensitive to a grammatical scale present in
direct-inverse languages.

# Analyses

The analyses implemented in the direct-inverse library are described in
[Drellishak
2009](http://depts.washington.edu/uwcl/matrix/sfd/Drellishak%20-%20Widespread%20but%20Not%20Universal.pdf),
Section 4.2.

# Upcoming Work

One of the current limitations of Grammar Matrix Customization system is
lack of support of word order inverses. Adding support for this
grammatical phenomenon, involving interaction of inverses with word
order, would be one of the possible directions of broadening Grammar
Matrix coverage of direct-inverse languages.

# References

Drellishak, S. (2009). [Widespread but Not Universal: Improving the
Typological Coverage of the Grammar
Matrix](http://depts.washington.edu/uwcl/matrix/sfd/Drellishak%20-%20Widespread%20but%20Not%20Universal.pdf).
PhD thesis, University of Washington.

-   bibtex:

    @phdthesis{Drellishak:09,  
    author = {Scott Drellishak},  
    year = {2009},  
    title = {Widespread but Not Universal: Improving the Typological
    Coverage of the {G}rammar {M}atrix},  
    school = {University of Washington}  
    }

Givón, T. 1994. The Pragmatics of De-transitive Voice: Functional and
Typological Aspects of Inversion. In T. Givón (ed.), Voice and
Inversion, pages 3–44, Amsterdam: Benjamins.

-   bibtex:

    @chapter{Givón:1994,  
    author = {Talmy Givón},  
    year = {1994},  
    book = {Voice and Inversion},  
    editor = {Talmy Givón},  
    title = {The Pragmatics of De-transitive Voice: Functional and
    Typological Aspects of Inversion},  
    publisher = {Amsterdam: Benjamins},  
    pages = {3-44}  
    }
