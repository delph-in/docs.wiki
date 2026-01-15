# Documentation for the Grammar Matrix Customization Light Verb Constructions Library

## Intro
This document explains how to fill out the [Light Verb Constructions](http://www.delph-in.net/matrix/customize/matrix.cgi?subpage=lvc) page of the Grammar Matrix Customization questionnaire and presents background information on the light verb constructions library of the Grammar Matrix Customization System (Bender et al., 2002; Bender and Flickinger, 2005; Bender et al., 2010). General instructions on using the questionnaire can be found [here](/MatrixDocTop#General_instructions_on_how_to_use_the_questionnaire).

## Citing the Light Verb Constructions Library
The standard reference for the Light Verb Constructions library and its implementations is [Wueger 2025](https://www.proquest.com/dissertations-theses/modeling-light-verb-constructions-lingo-grammar/docview/3230303431/se-2). The full references and .bib entries can be found
[here](#References).

## Options

### 1. Coverb Type

You can indicate whether noun and/or verb coverbs are allowed in your language. This option is used to determine whether LVCs are possible in your language (therefore, if one of these options is not selected, this library will not function as intended). For example, Bardi allows both noun and verb coverbs (Claire Bowern. 2012. _A grammar of Bardi._ Berlin, Boston: De Gruyter Mouton.), so you would choose both options from the options provided below: 

```
What possible coverbs are allowed in your language?
(selecting one or more of these options will allow you to add coverbs of that type to the lexicon)
  [] Noun Coverbs
  [] Verb Coverbs
```

If you select either of these options (or both), corresponding questions will appear that allow you to indicate if the noun/verb coverb can pick up dependents on its own. For a noun coverb, this includes determiners, modifiers, and complements. For verb coverbs, this includes a modifiers and complements. In English, noun coverbs can pick up dependents (e.g. "Jordan takes a shower" where the noun coverb "shower" has the determiner "a"), so you would choose the "yes" option for the first question shown below:

```
Can noun coverbs pick up dependents on their own (e.g. determiner, modifier, complement)?
  () yes
  () no

Can verb coverbs pick up dependents on their own (e.g. modifier, complement)?
  () yes
  () no
```

### 2. Word Order

You can indicate where, with respect to the light verb, the coverb appears in your language. This can be before, after, or both before and after the light verb. For example, in Persian, the coverb must be before the light verb:

||coverb||object|light verb|
|---|---|---|---|---|
|Omid|dast|be|gol-hā|zan-ad|
|Omid|hand|to|flower-PL|hit-3SG|
|'Omid touches the flowers.'|||||

(Danièle Godard & Pollet Samvelian. 2021. Complex predicates. _Head-Driven Phrase Structure Grammar: The handbook 9._ 419.)

Therefore, you would select the first option from the ones shown below:

```
The word order within an LVC is:
  () The coverb is before the light verb
  () The coverb is after the light verb
  () The coverb can be before or after the light verb
```

You can also specify whether a coverb (or the constituent it heads) needs to be immediately adjacent to a light verb or if other elements (e.g. a subject or object) can intervene. For example, Persian does not require this (as shown in the above example), so you would select the "no" option from the ones shown below:

```
Does a coverb (or the constituent it heads) have to be immediately adjacent to a light verb?
  () yes
  () no
```

### 3. Valence Options

This library currently allows for two valence options for light verbs: the light verb can either take just the coverb and/or the coverb and one other complement as arguments. This allows for light verbs to behave intransitively or transitively. In Japanese, both valence options are possible for light verbs, so you would select both options shown below:

```
What possible valence options are allowed for light verbs in your language?
  [] A light verb can take just a coverb as an argument (i.e. intransitive)
  [] A light verb can take a coverb plus an additional complement as arguments (i.e. transitive)
```

### 4. Bleached Light Verbs

This library allows for bleached/semantically empty light verbs. For example, Japanese allows for bleached light verbs, so you would select the "yes" option shown below:

```
Are bleached (semantically empty) verbs possible in your language?
  () yes
  () no
```

If you select "yes" for the above question, a corresponding question will appear that allows you to specify if only some or all of the light verbs are bleached in your languages. For example, since Japanese only has one light verb _suru_ (which is bleached), you would select the "yes" option shown below (Yo Matsumoto. 1996. A syntactic account of light verb phenomena in Japanese. _Journal of East Asian Linguistics_ 5(2). 107–149.):

```
Are all light verbs bleached in your language?
  () yes
  () no
```

## Analyses

## Upcoming Work

## References

Wueger, Tara. 2025. Modeling Light Verb Constructions in the LinGO Grammar Matrix. University of
Washington MS Thesis. https://www.proquest.com/dissertations-theses/modeling-light-verb-constructions-lingo-grammar/docview/3230303431/se-2.

-   bibtex:

    @mastersthesis{wueger2025mastersthesis,  
    title = {{M}odeling {L}ight {V}erb {C}onstructions in the {LinGO} {G}rammar {M}atrix},  
    author = {Wueger, Tara},  
    year = {2025},  
    school = {University of Washington},  
    type = {MS Thesis},  
    url = {https://www.proquest.com/dissertations-theses/modeling-light-verb-constructions-lingo-grammar/docview/3230303431/se-2},  
    }
