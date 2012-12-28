# Documentation for the Grammar Matrix Customization Lexicon Library

# Introduction

The [Lexicon
page](http://www.delph-in.net/matrix/customize/matrix.cgi?subpage=lexicon)
interacts with virtually every library in the customization system. On
the Lexicon page, the user can define various lexical types. The
features and values available to use in the definition of these lexical
types depend on the answers to other parts of the questionnaire.

# Options

## General

The Lexicon page provides means to define grammatical properties of
nouns, transitive and intransitive verbs, auxiliaries, determiners and
case-marking adpositions. The Lexicon page bears a red question mark
when unfilled. It is possible to create a grammar with an empty lexicon,
but generally assumed that it makes sense to define at least a noun and
two verb types (typically intransitive and transitive) so that the
grammar will be able to parse something. The question mark disappears as
soon as at least one noun type and two verb types are given Nouns and
verbs that partially share grammatical properties can be defined as a
hierarchy, where a general supertype defines properties shared by more
than one class of nouns or verbs. The noun or verb classes that exhibit
these shared properties will inherit them from the supertype (see the
specific documentation on noun and verb classes for details)

## Nouns

The following information can be provided for each noun type:

-   Type name
-   supertypes
-   Features (name value)
-   Stems (Spelling Predicate)
-   Morphotactic constraints

A more detailed description of each of these features follows below
(**note**: currently under development)

### Type name

Defines the name of the class of nouns. It should be noted that:

\* The suffix *-noun-lex* will be added to the given name, e.g. *mass*
becomes *mass-noun-lex* and *mass-noun*, *mass-noun-noun-lex* \* Noun
types without a type name will be numbered: *noun1-noun-lex*,
*noun2-noun-lex*, etc. \* Good engineering style: pick transparent
names, such as *mass* and *count*, *1st-sg-pro*, *1st-pl-incl-pro*
rather than cryptic names

### Supertypes

This dropbox allows you to select supertypes of the noun-class. The
dropbox will contain all other noun types you have defined, the order is
not relevant. You can select several supertypes. This is useful if you
want to cross-classify properties such as grammatical gender and
countability for classes of nouns.

A noun inherits the feature values of its supertype. For instance:

-   noun\_type has feature Name: PERSON Value: 3rd
-   noun\_type2 has supertype noun1

In the resulting grammar, all nouns belonging to the class of
noun\_type2 will be 3rd person.

Next to **Noun Types**, you find a(n experimental) link saying
*visualize noun hierarchy*. It will display the supertype relations that
are defined at that moment as a hierarchy.

Cycles of inheritance are not allowed (and they do not make sense
anyway). So if noun\_type2 is a supertype of noun\_type1, noun\_type1
may not be a supertype of noun\_type2. Note that the supertype-subtype
relation is transitive, so if *a := b* indicates a supertype relation
where *b* is supertype of *a*, the following is forbidden as well:

    a := b.
    b := c.
    c := a.

In the supertype hierarchy above, *c* is a supertype of *a* through *b*.
So *a* cannot be a supertype of *c*

**CAREFUL!!!!!!**

1.  If no type name is given and default name *nounN* is used, it is
    possible to define that nounN is a supertype of another noun **but
    this will be ignored completely as the grammar is created** (there
    is a bug report about this problem and it will hopefully be fixed
    soon)

2.  Validation does not check whether constraints on supertypes and
    subtypes are compatible. This means that grammars with such errors
    can be created by the customization system, **but they will not load
    in lkb and cannot be compiled to work with PET or ACE**.

An example of point 2. would be the following:

    NounType 1
    Type name: 2nd-sg
    supertype: 3rd-sg
    Feature: PERSON 2nd

    NounType 2
    Type name: 3rd-sg

    Feature: PERSON 3rd

The 2nd-sg noun will inherit the property \[PERSON 3rd\] from the 3rd-sg
noun, but have the property of \[PERSON 2nd\] its own definition.
Assuming that 3rd and 2nd are conflicting values, the grammar contains
an ill-defined type. The following hierarchy would be possible:

    NounType 1
    Type name: 2nd-sg
    supertype: 3rd-sg
    Feature: PERSON 2nd

    NounType 2
    Type name: 3rd-sg

    Feature: PERSON 3rd, 2nd

In this case, Noun Type 2 will have a value for PERSON that is an
underspecification of 2nd and 3rd. This value can unify with the value
of Noun Type 1.

There is a bug report for this problem, but it is extremely hard to
solve at validation. So for now and the near future: pay attention with
inheritance.

-   <span class="small">\[ This documentation is under construction.
    When it is more complete, this section should describe the effects
    of the various options provided in this library in terms of the
    behavior of the grammar. It is also a good place for tips on how to
    get the most from the library. \]</span>

# Analyses

-   <span class="small">\[ This documentation is under construction.
    When it is more complete, this section should describe the analyses
    that are implemented as part of this library and/or point to
    publications where those analyses are described. \]</span>

# Upcoming Work

-   <span class="small">\[ This documentation is under construction.
    When it is more complete, this section should describe any
    modifications to or enhancements of this library that are either in
    progress or planned. \]</span>

# References
