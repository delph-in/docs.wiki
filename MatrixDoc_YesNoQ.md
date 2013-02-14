# Documentation for the Grammar Matrix Customization Yes/No Questions Library

-   <span class="small">\[ This documentation is under construction.
    When it is more complete, this section should describe the effects
    of the various options provided in this library in terms of the
    behavior of the grammar. It is also a good place for tips on how to
    get the most from the library. \]</span>

# Introduction

This document explains how to fill out the [Matrix Yes/No
Questions](http://www.delph-in.net/matrix/customize/matrix.cgi?subpage=matrix-yes-no)
page of the Grammar Matrix Customization questionnaire and presents
background information on the Matrix Yes/No Questions library of the
Grammar Matrix Customization System (Bender et al., 2002; Bender and
Flickinger, 2005; Bender et al., 2010). General instructions on using
the questionnaire can be found
[here](/MatrixDocTop#General_instructions_on_how_to_use_the_questionnaire).

# Citing the Matrix Yes/No Questions Library

The standard reference for the Matrix Yes/No Questions Library and its
implementations is [Bender & Flickinger,
2005](http://faculty.washington.edu/ebender/papers/modules05.pdf). The
full reference and .bib entry can be found
[here](/MatrixDoc/YesNoQ#References).

# Options

The [Matrix Yes/No
Questions](http://www.delph-in.net/matrix/customize/matrix.cgi?subpage=matrix-yes-no)
page allows you to specify strategy/strategies that your language uses
to form matrix yes-no questions. You can either choose from three
pre-defined options below or skip this section entirely, in which case
your grammar will not include a question-forming strategy.

Grammar Matrix customization system offers three pre-defined options for
strategies employed to form matrix yes/no questions, described in more
detail below.

**A separate question particle**

First strategy used by languages to form matrix yes/no questions
described on the [Matrix Yes/No
Questions](http://www.delph-in.net/matrix/customize/matrix.cgi?subpage=matrix-yes-no)
page is the use of a separate question particle. Question particles can
occupy different positions in the sentence. Grammar Matrix currently
offers two pre-defined options for question particle positions:

-   sentence initial  

-   sentence final  

If a question particle in your language occupies some other position,
you can still choose one of the pre-defined options below and later
manually modify your\_language.tdl file. Please also add the spelling of
the question particle as requested on the [Matrix Yes/No
Questions](http://www.delph-in.net/matrix/customize/matrix.cgi?subpage=matrix-yes-no)
page.

An example of a language that uses a question particle to form matrix
yes/no questions is Russian. Russian question particle *li* (sometimes
also referred to as "clitic") is placed after the first phonological
word in the matrix yes/no questions (King 1995), so it usually occupies
second or third position in the sentence. Since Grammar Matrix
customization system does not currently cover question particles that
are neither sentence initial, nor sentence final, the best solution for
a question formation strategy for a language like Russian is to choose
one of the options above (sentence initial or sentence final) and
manually edit your\_language.tdl file later.

Below is a snippet of code from choices file related to question
formation in Russian:

    section=matrix-yes-no
    q-part=on
    q-part-order=after
    q-part-orth=li
    q-inv-verb=main

Note that a sentence final position is chosen for the question particle
on the [Matrix Yes/No
Questions](http://www.delph-in.net/matrix/customize/matrix.cgi?subpage=matrix-yes-no)
page reflected in this line:

    q-part-order=after

thus requiring a later modification of russian.tdl file to reflect the
real position of the particle in the sentence.

**Verbal inflection**

Verbal inflection is another strategy used by languages to form matrix
yes/no questions. Please note that if you indicate that your language
uses verbal inflection, your starter grammar will include a feature
\[QUESTION plus\], which can be used on the

, your starter grammar will include the features \[TENSE tense\],
\[ASPECT aspect\], \[SITUATION situation\], and \[MOOD mood\], with
values based on the choices you make on the [Matrix Yes/No
Questions](http://www.delph-in.net/matrix/customize/matrix.cgi?subpage=matrix-yes-no)
customization page.

-   **Verbal inflection**: Checking this box enables a features called
    question with possible value plus for use in defining morphemes on
    the lexicon page. Defining morphemes that specify \[QUESTION plus\]
    will produce lexical rules that add the semantics of questions.  
      

**Subject-verb inversion**

-   **Subject-verb inversion**:  

    -   main verbs only  

    -   auxiliaries only  

    -   any verb.  

If your language uses a separate question particle to form matrix yes/no
questions, please specify whether this question particle occupies an
initial or final position in the sentence. If this question particle
occupies a different position in the sentence, you can skip this
section. An example of a question clitic that occupies neither sentence
initial, nor sentence final position is Russian clitic ***ли*** that
usually attaches to the first constituent in the sentence. If a question
clitic in your language behaves similarly to this Russian clitic, you
can skip this section and move to the next one. Note that you will have
to manually modify your grammar files accordingly, if you want your
grammar to cover yes/no questions.

# Analyses

The choices you make on the [Matrix Yes/No
Questions](http://www.delph-in.net/matrix/customize/matrix.cgi?subpage=matrix-yes-no)
customization page will also affect the lexical types
(your\_language\_name.tdl file) and possibly inflectional rules
(irules.tdl file).

**Verbal inflection**

As mentioned in the questionnaire, if your language uses verbal
inflection for yes/no matrix question forming and you choose a
corresponding option on the [Matrix Yes/No
Questions](http://www.delph-in.net/matrix/customize/matrix.cgi?subpage=matrix-yes-no)
page, your grammar will include feature \[QUESTION\] with possibly a
value \[PLUS\] to be used in defining morphemes on the
[Lexicon](http://www.delph-in.net/matrix/customize/matrix.cgi?subpage=lexicon)
page. If/when you define a morpheme with value \[QUESTION plus\], this
will create lexical rules adding question semantics to your grammar.

**Subject-verb inversion**

If your language uses inversion of the subject and the main verb for
yes/no question forming, this strategy is implemented through a lexical
rule that (1). relocates the subject (SUBJ ) to the first position in
the COMPS list, and (2). assigns a positive value to inverted feature
INV on verbs.

If your language uses inversion of the subject and the auxiliary verb
for yes/no question forming, this strategy is implemented through
constraining the basic inversion lexical rule (for inversion of the
subject and the main verb, as described above) to apply only to
auxiliary verbs.

If you have selected any of the yes/no question marking strategies
above, your grammar will assign \[ques\] value to SF in semantic INDEX
for questions because of this constraint in matrix.tdl:

    interrogative-clause := basic-non-rel-clause & 
      [ SYNSEM.LOCAL.CONT.HOOK.INDEX.SF ques ].

# Upcoming Work

This library is one of the original ones from [Bender and Flickinger
2005](http://faculty.washington.edu/ebender/papers/modules05.pdf) and
has yet to be reworked and put on a firm typological foundation. While
there is no current plans to do so, this would make a good MA/MS-sized
thesis topic.

(from Bender & Flickinger 2005: "Future work on this module includes
support for ‘intonation questions’, where the same string can be
associated with either proposition or question semantics, as well as the
integration of declarative/interrogative punctuation contrasts."

# References

King, T. H. (1995). Configuring Topic and Focus in Russian.
Dissertation.

-   bibtex:

    @phdthesis{King:1995, author = {T. H. King}, year = {1995}, title =
    {Configuring Topic and Focus in Russian} }

Jeju Island, Korea.

-   bibtex:

    @article{Bender & Flickinger:05,  
    author = {Bender, E., & Flickinger, D.},  
    year = {2005},  
    title = {Rapid prototyping of scalable grammars: Towards modularity
    in extensions to a language-independent core},  
    conference = {In Proceedings of the 2nd International Joint
    Conference on Natural Language Processing IJCNLP-05
    (Posters/Demos)},  
    location = {Jeju Island, Korea} }

Bender, E., & Flickinger, D. 2005. [Rapid prototyping of scalable
grammars: Towards modularity in extensions to a language-independent
core](http://faculty.washington.edu/ebender/papers/modules05.pdf). In
Proceedings of the 2nd International Joint Conference on Natural
Language Processing IJCNLP-05 (Posters/Demos), Jeju Island, Korea.

-   bibtex:

    @article{Bender & Flickinger:05,  
    author = {Bender, E., & Flickinger, D.},  
    year = {2005},  
    title = {Rapid prototyping of scalable grammars: Towards modularity
    in extensions to a language-independent core},  
    conference = {In Proceedings of the 2nd International Joint
    Conference on Natural Language Processing IJCNLP-05
    (Posters/Demos)},  
    location = {Jeju Island, Korea} }
