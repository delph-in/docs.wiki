# Overview

Language classification

## Status

### 13 Oct

A quick experiment with
\[<http://search.cpan.org/~ambs/Lingua-Identify-0.23/lib/Lingua/Identify.pm>
Lingua::Identify\] yielded promising results with little effort. Most
documents were, as expected, classified as either English or Norwegian;
text files containing gibberish tended to be assigned random languages
such as Afrikaans or Somali. The most potential for error seem to be in
the files classified as French and Swedish.

The full results are in
\[<http://heim.ifi.uio.no/olasba/nora/noralang.log>\] (or
\~olasba/noralang.log on ps). This list has been used to categorize my
working copy of the converted text in
/logon/scratch/olasba/nora0908/logon/scratch/nora/pdf/

#### Details

The biggest problem with Lingua::Identify was a large percentage of
misclassifying Norwegian as Turkish, which required disabling 'tr' like
so:

```
   1 Lingua::Identify::deactivate_language('tr');
```

The most accurate methods for separating Norwegian from English seemed
to be 4-grams (strictly speaking, 4-graphs) and stopwords.

```
   1 my @guess = langof({method=>{smallwords=>0.8, ngrams4=>1.2}}, $text);
```

Sourcecode is in
\[<http://heim.ifi.uio.no/olasba/nora/identifylang03.pl.txt>\]

-   <sup>—Ola</sup>
