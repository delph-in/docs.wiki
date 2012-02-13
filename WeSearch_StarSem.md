Some notes on the [StarSEM 2012 shared
task](http://www.clips.ua.ac.be/sem2012-st-neg/).

# Training data

3,640 sentences with 989 instances of negation.

99 instances have no scope; 101 instances have a discontinuous scope
that is not bridged by the cue.

371 instances have no event; 14 instances have discontinuous events. In
6 instances the event lies outside of the scope---these seem to be
annotation errors:

-   ... only <span class="u">an</span> **un***ambitious* <span
    class="u">one who abandons a London career for the country</span>
    ...

-   ... <span class="u">an</span> **un***justifiable* <span
    class="u">intrusion</span>, ...

-   <span class="u">It</span> **never** *recovered* <span class="u">from
    the blow</span>, ...

-   "But <span class="u">I</span> *cant **<span class="u">forget
    them</span>, Miss Stapleton," said I.***

-   ***... and means to** *spare **no **<span class="u">pains or
    expense</span> to restore the grandeur of his family. **

-   Coming down with an un***signed* <span class="u">warrant</span>. **

Collins' coverage of the training data is 99.4%. **

Collins can't lemmatise contractions, e.g. can't = &lt;unknown&gt; **

## Some examples

Following [Morante et al's
(2011)](http://www.clips.ua.ac.be/annotation-of-negation-cues-and-their-scope-guidelines-v10)
conventions of 'bold for cues, <span class="u">underline</span> for
scope and *italic* for events. **

HoundOfTheBaskervilles\_ch1, s1. prefixal cue, weirdness **

1.  

Mr. Sherlock Holmes, who was usually very late in the mornings, save
upon <span class="u">those</span> not 'in**<span class="u">frequent
occasions when he was up all night</span>, was seated at the breakfast
table. **

Mr. Sherlock Holmes, who was usually very late in the mornings, save
upon <span class="u">those</span>

not **<span class="u">infrequent occasions when he was up all
night</span>, was seated at the breakfast table. **

Mr. Sherlock Holmes, <span class="u">who </span>*<span
class="u">was</span>* usually <span class="u">very </span>*<span
class="u">late</span>* in the mornings, 'save

<span class="u">upon those not infrequent occasions when he was up all
night</span>, was seated at the breakfast table. **

HoundOfTheBaskervilles\_ch1, s12, prefixal cue **

Since <span class="u">we have been so</span> **un***<span
class="u">fortunate</span>* as to miss him and have no notion of his
errand, this accidental souvenir becomes of importance. **

HoundOfTheBaskervilles\_ch1, s67: discontinuous scope **

If <span class="u">he was</span> in the hospital and yet 'not **<span
class="u">on the staff</span> he could only have been a house-surpeon or
a house-physician: little more than a senior student. **

HoundOfTheBaskervilles\_ch1, s8: weirdness

It is my experience that it is only an amiable man in this world who
receives testimonials, only <span class="u">an</span>

un***ambitious* <span class="u">one who abandons a London career for the
country</span>, and only an absent-minded one who leaves his stick and
not his visiting-card after waiting an hour in your room. **

HoundOfTheBaskervilles\_ch1, s89: discontinuous scope

<span class="u">The dog's jaw</span>, as shown in the space between
these marks, <span class="u">is</span> too broad in my opinion for a
terrier and 'not

*<span class="u">broad</span>*<span class="u"> enough for a
mastiff</span>. **

HoundOfTheBaskervilles\_ch3, s235: Multi-word cue, discontinuous scope
**

Then, again, whom was he waiting for that night, and why was <span
class="u">he </span>*<span class="u">waiting</span>* for him in the yew
alley ***rather than** <span class="u">in his own house</span>?"*

*HoundOfTheBaskervilles\_ch4, s154: contracted cue*

*But as to my uncle's death: well, it all seems boiling up in my head,
and <span class="u">I </span>*<span class="u">can</span>t **<span
class="u">get it clear yet</span>.**

**HoundOfTheBaskervilles\_ch4, S194: weirdness**

Not for the world**, my dear Watson.**

## Instances of cues

|      |                      |                |
|------|----------------------|----------------|
| Frq. | Cue                  | POS            |
| 346  | not                  | RB             |
| 137  | no                   | DT             |
| 71   | un                   | JJ             |
| 64   | no                   | UH             |
| 58   | never                | RB             |
| 55   | nothing              | NN             |
| 36   | n't                  | RB             |
| 24   | without              | IN             |
| 22   | less                 | JJ             |
| 18   | no                   | RB             |
| 17   | in                   | JJ             |
| 16   | im                   | JJ             |
| 12   | none                 | NN             |
| 8    | n't                  | JJ             |
| 6    | 't                   | RB             |
| 6    | n't                  | VB             |
| 5    | n't                  | NN             |
| 5    | no                   | NNP            |
| 5    | ir                   | JJ             |
| 4    | nor                  | CC             |
| 4    | un                   | RB             |
| 4    | less                 | RB             |
| 4    | in                   | RB             |
| 3    | dis                  | NN             |
| 3    | not                  | VB             |
| 3    | less                 | NN             |
| 2    | '&lt;NULL&gt;'       | '&lt;NULL&gt;' |
| 2    | not                  | JJ             |
| 2    | un                   | NN             |
| 2    | not                  | NN             |
| 2    | un                   | IN             |
| 2    | nowhere              | RB             |
| 2    | by\_no\_means        | IN\_DT\_NN     |
| 2    | prevent              | VB             |
| 2    | n't                  | NNP            |
| 2    | 't                   | NN             |
| 2    | im                   | RB             |
| 2    | on\_the\_contrary    | IN\_DT\_NN     |
| 1    | rather\_than         | RB\_IN         |
| 1    | nobody               | NN             |
| 1    | been                 | VBN            |
| 1    | fail                 | VBP            |
| 1    | neither\_\*\_nor     | CC\_\*\_CC     |
| 1    | absence              | NN             |
| 1    | other                | JJ             |
| 1    | nothing\_at\_all     | NN\_IN\_DT     |
| 1    | can                  | MD             |
| 1    | neglected            | VBN            |
| 1    | ir                   | RB             |
| 1    | un                   | VBG            |
| 1    | refused              | VBD            |
| 1    | the                  | DT             |
| 1    | yet                  | RB             |
| 1    | never                | NNP            |
| 1    | save                 | VBP            |
| 1    | not\_for\_the\_world | RB\_IN\_DT\_NN |
| 1    | un                   | VBN            |
| 1    | signs                | NNS            |
| 1    | in                   | NNS            |
| 1    | no                   | JJ             |
| 1    | unusual              | JJ             |
| 1    | dis                  | VBN            |
| 1    | neither\_\*\_nor     | DT\_\*\_CC     |
| 1    | by\_no\_means        | IN\_RB\_VBZ    |
| 1    | not\_\*\_not         | RB\_\*\_RB     |
| 1    | except               | IN             |
| 1    | dis                  | JJ             |
