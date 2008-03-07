# Japanese English Statistical Machine Translation

**Disclaimer:** This page is for notes and discussion of work in
progress on SMT between Japanese and English. It is unlikely to be
understandable or useful to anyone outside the project.

Results:

|                    |                    |                    |                    |            |          |
|--------------------|--------------------|--------------------|--------------------|------------|----------|
| Model              | Test 1 BLEU        | Test 2 BLEU        | Test 3 BLEU        | Time taken | Comments |
| Model 1 JE         |                    |                    |                    | 2 weeks    | JST data |
| Model 2 JE         |                    |                    |                    |            |          |
| Model 3 JE (Mecab) | 18.39 without MERT | 18.30 without MERT | 18.55 without MERT |            |          |
| Model 4 JE (Juman) | 17.50 without MERT | 18.63 without MERT | 20.01 without MERT |            |          |

-   JST data 100,000 sentence pairs

## Models Under Construction

Model 1: (Lowercase English, No Punctuation; Mecab Tokenized Japanese,
POS from [MeCab](/MeCab) (is it really chasen??) & no punctuation)
sentence.lc.np.pose.en sentence.np.tokm.posm.ja

Model 2: (Lowercase English; Punctuation; Mecab Tokenized Japanese, POS
from [MeCab](/MeCab) (is it really chasen??) & Punctuation)
sentence.lc.p.pose.en sentence.p.tokm.posm.ja

Model 3: (Lowercase English, No Punctuation; Mecab Tokenized Japanese,
POS fromChasen & no punctuation) sentence.lc.np.pose.en
sentence.np.tokc.posm.ja

Model 4: (Lowercase English, No Punctuation; Juman Tokenized Japanese,
POS from Juman & no punctuation) sentence.lc.np.pose.en
sentence.np.tokj.posm.ja

Model 5: (Lowercase English, No Punctuation; lemmatized in both
languages & no punctuation) sentence.lc.np.dicm.pose.en
sentence.np.tokj.dicj.posm.ja

Model 6: (best of 1-5 + NE) do NE on both languages and add as a factor
Francis\|n\|name-B Bond\|n\|name-M was\|v\|O here\|n\|O (or
here\|n\|place-B, depending on your tagger)

-   Sort of inspired by work at ATR *Introducing Translation Dictionary
    Into Phrase-based SMT*.

-   Which NE? Try \[<http://nlp.cs.nyu.edu/ene> Sekine's\]

Model 7: (best of 1-5 + NE variant) do NE on both languages and filter
out NEs that don't align in preprocessing. e.g: compare the results
(maybe taking only the intersection) then you can ge better results, as
the cues must be different in the two languages.

lc = lowercase np = no punctuation p = punctuation tokc = Chasen
Tokenized tokj = Juman Tokenized tokm = Mecab Tokenized dicj = Root Form
from Juman dicm = Root Form from MORPH English Morphological Tagger pose
= POS Adawati Maximum Entropy Tagger posc = POS Chasen posj = POS Juman
posm = POS [MeCab](/MeCab) en = english ja = japanese

Sample File Names: sentences.lc.p.pose.en sentences.p.tokm.posm.ja

## Other Ideas

-   Use French from <http://wwwcyg.utc.fr/tatoeba/> to cross align on
    Tanaka Corpus

## Data Sources
