# Note

## columns

1.  ordinary: the ordinary grammar (using neither unknown word handling
    nor bridge rules)
2.  unk: unknown word handling (the YY mode (ZhongYYMode))
3.  br: robust parsing with bridge rules
4.  unk+br: unknown word handling and robust parsing
5.  generation: using the result of \[1\] as the input MRSes (\# of
    generated items / \# of parse items)
6.  end-to-end: \# of generated items / \# of input sentences

## abbreviations

1.  auto: lexical items automatically constructed from the Sinica
    treebank
2.  punct: robust text handling, such as punctuations, symbols,
    interjection

# Development Data

## mrs

|          |            |          |     |     |        |            |            |
|----------|------------|----------|-----|-----|--------|------------|------------|
| Changes  | Date       | ordinary | unk | br  | unk+br | generation | end-to-end |
| w/o auto | 2015/03/12 | ordinary | unk | br  | unk+br | generation | end-to-end |
| auto     | 2015/03/12 | ordinary | unk | br  | unk+br | generation | end-to-end |
| punct    | 2015/03/12 | ordinary | unk | br  | unk+br | generation | end-to-end |

## ntumc

|          |            |          |     |     |        |            |            |
|----------|------------|----------|-----|-----|--------|------------|------------|
| Changes  | Date       | ordinary | unk | br  | unk+br | generation | end-to-end |
| w/o auto | 2015/03/12 | ordinary | unk | br  | unk+br | generation | end-to-end |
| auto     | 2015/03/12 | ordinary | unk | br  | unk+br | generation | end-to-end |
| punct    | 2015/03/12 | ordinary | unk | br  | unk+br | generation | end-to-end |

## pctb-dev (the first 5,000 sentences)

|          |            |          |     |     |        |            |            |
|----------|------------|----------|-----|-----|--------|------------|------------|
| Changes  | Date       | ordinary | unk | br  | unk+br | generation | end-to-end |
| w/o auto | 2015/03/12 | ordinary | unk | br  | unk+br | generation | end-to-end |
| auto     | 2015/03/12 | ordinary | unk | br  | unk+br | generation | end-to-end |
| punct    | 2015/03/12 | ordinary | unk | br  | unk+br | generation | end-to-end |

## sinica-dev (the first 5,000 sentences (nltk\_data))

|          |            |          |     |     |        |            |            |
|----------|------------|----------|-----|-----|--------|------------|------------|
| Changes  | Date       | ordinary | unk | br  | unk+br | generation | end-to-end |
| w/o auto | 2015/03/12 | ordinary | unk | br  | unk+br | generation | end-to-end |
| auto     | 2015/03/12 | ordinary | unk | br  | unk+br | generation | end-to-end |
| punct    | 2015/03/12 | ordinary | unk | br  | unk+br | generation | end-to-end |

# Test Data

## jec

|          |            |          |     |     |        |            |            |
|----------|------------|----------|-----|-----|--------|------------|------------|
| Changes  | Date       | ordinary | unk | br  | unk+br | generation | end-to-end |
| w/o auto | 2015/03/12 | ordinary | unk | br  | unk+br | generation | end-to-end |
| auto     | 2015/03/12 | ordinary | unk | br  | unk+br | generation | end-to-end |
| punct    | 2015/03/12 | ordinary | unk | br  | unk+br | generation | end-to-end |

## fu-berin

|          |            |          |     |     |        |            |            |
|----------|------------|----------|-----|-----|--------|------------|------------|
| Changes  | Date       | ordinary | unk | br  | unk+br | generation | end-to-end |
| w/o auto | 2015/03/12 | ordinary | unk | br  | unk+br | generation | end-to-end |
| auto     | 2015/03/12 | ordinary | unk | br  | unk+br | generation | end-to-end |
| punct    | 2015/03/12 | ordinary | unk | br  | unk+br | generation | end-to-end |

## mcg-smallest

|          |            |          |     |     |        |            |            |
|----------|------------|----------|-----|-----|--------|------------|------------|
| Changes  | Date       | ordinary | unk | br  | unk+br | generation | end-to-end |
| w/o auto | 2015/03/12 | ordinary | unk | br  | unk+br | generation | end-to-end |
| auto     | 2015/03/12 | ordinary | unk | br  | unk+br | generation | end-to-end |
| punct    | 2015/03/12 | ordinary | unk | br  | unk+br | generation | end-to-end |

## mcg-wxl

|          |            |          |     |     |        |            |            |
|----------|------------|----------|-----|-----|--------|------------|------------|
| Changes  | Date       | ordinary | unk | br  | unk+br | generation | end-to-end |
| w/o auto | 2015/03/12 | ordinary | unk | br  | unk+br | generation | end-to-end |
| auto     | 2015/03/12 | ordinary | unk | br  | unk+br | generation | end-to-end |
| punct    | 2015/03/12 | ordinary | unk | br  | unk+br | generation | end-to-end |

## pctb-test (the second 5,000 sentences)

|          |            |          |     |     |        |            |            |
|----------|------------|----------|-----|-----|--------|------------|------------|
| Changes  | Date       | ordinary | unk | br  | unk+br | generation | end-to-end |
| w/o auto | 2015/03/12 | ordinary | unk | br  | unk+br | generation | end-to-end |
| auto     | 2015/03/12 | ordinary | unk | br  | unk+br | generation | end-to-end |
| punct    | 2015/03/12 | ordinary | unk | br  | unk+br | generation | end-to-end |

## sinica-test (the second 5,000 sentences (nltk\_data))

|          |            |          |     |     |        |            |            |
|----------|------------|----------|-----|-----|--------|------------|------------|
| Changes  | Date       | ordinary | unk | br  | unk+br | generation | end-to-end |
| w/o auto | 2015/03/12 | ordinary | unk | br  | unk+br | generation | end-to-end |
| auto     | 2015/03/12 | ordinary | unk | br  | unk+br | generation | end-to-end |
| punct    | 2015/03/12 | ordinary | unk | br  | unk+br | generation | end-to-end |
