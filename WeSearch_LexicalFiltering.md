# Background

Working with a lattice of lexical hypotheses and an (über)tagger, we
seek to develop a filtering function that discards unlikely hypotheses.
The formalisation of the lexical filtering process may be found
\[<http://dl.dropbox.com/u/680530/WeSearch/Lexical%20Filtering/formalisation.pdf>
here\].

# TNT output for filtering of LE types

One such filter function maps PTB tags output from the TNT tagger onto
LE Types. Mappings may be derived intuitively from inspection of a
\[<http://dl.dropbox.com/u/680530/WeSearch/Lexical%20Filtering/tnt.le.confusion.pdf>
confusion matrix\] detailing the choices of TNT with respect to LE
types.

An alternative approach is to programmatically find mappings based on
the preferred outcomes of lexical filtering, (i.e. gains in parser
efficiency versus losses in parser accuracy and coverage). These
outcomes may be approximated by examining the relations between TNT
precision, TNT recall and the lexical ambiguity of LE types.

Frequency of LE types, cross-validated across subsets of the
[WeScience](WeScience) corpus:

|          |               |               |
|----------|---------------|---------------|
| **type** | **frequency** | **std. dev.** |
| n        | 3830          | 450           |
| v        | 1712          | 237           |
| p        | 1401          | 132           |
| d        | 1119          | 124           |
| aj       | 1073          | 126           |
| av       | 411           | 58            |
| c        | 381           | 43            |
| cm       | 129           | 24            |
| pp       | 61            | 11            |
| pt       | 15            | 9             |
| x        | 1             | 1             |

ROC plots of the TNT performance on the most frequent LE types

\[<http://dl.dropbox.com/u/680530/WeSearch/Lexical%20Filtering/roc.png>\]

A plot of the precision vs. filter rate for each handled LE type, where
the filter rate is calculated according to le type (l) and probability
threshold (t):

\[<http://dl.dropbox.com/u/680530/WeSearch/Lexical%20Filtering/filter-rate.png>\]

\[<http://dl.dropbox.com/u/680530/WeSearch/Lexical%20Filtering/filtering.png>\]

Effective threshold ranges for LE Types:

|          |         |                   |                   |         |                   |                   |
|----------|---------|-------------------|-------------------|---------|-------------------|-------------------|
| **type** | **min** | **min-precision** | **min-filtering** | **max** | **max-precision** | **max-filtering** |
| n        | 0.36    | 0.93737           | 0.36853           | 1.00    | 0.97246           | 0.29400           |
| v        | 0.15    | 0.96925           | 0.09541           | 1.00    | 0.98677           | 0.06477           |
| p        | 0.36    | 0.92586           | 0.25249           | 1.00    | 0.96771           | 0.18468           |
| d        | 0.38    | 0.95638           | 0.50612           | 1.00    | 0.96796           | 0.46700           |
| aj       | 0.18    | 0.74427           | 0.51437           | 1.00    | 0.85327           | 0.40463           |
| av       | 0.28    | 0.83146           | 0.37179           | 1.00    | 0.91001           | 0.23647           |

# Related Work

-   Rebecca Driden (2009),
    \[<http://www.dridan.com/research/papers/dridan-phdthesis.pdf> Using
    Lexical Statistics to Improve HPSG Parsing\], PhD Thesis, Saarland
    University

-   Ninomiya, T., Matsuzaki, T., Miyao, Y., Tsuruoka, Y and Tsujii, J.
    (2010). HPSG Parsing with a Supertagger. In Bunt, H., Merlo, P., and
    Nivre, J. (Eds.):
    \[<http://www.springerlink.com/content/978-90-481-9351-6> Trends in
    Parsing Technology: Dependency Parsing, Domain Adaptation, and Deep
    Parsing\]. Springer, pp. 243-256.
