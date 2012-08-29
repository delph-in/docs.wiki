**SC corpus sense annotation alignment**

SC corpus has now been automatically aligned to the SemCor sense
annotations. The alignment process found realpred or gpred matches for
96.3% of SemCor word forms. The remaining word forms were either mapping
to elements treated by the ERG as semantically empty (e.g., copulas), or
treated as MWE by the ERG but not by [WordNet](/WordNet) (‘such+as’,
‘right+then’, ‘not+even’).

The alignment program generated modified DMRS files, with an optional
&lt;sense&gt; element:

&lt;node nodeid='10002' cfrom='0' cto='6'&gt;&lt;realpred lemma='first'
pos='a' sense='1'/&gt;&lt;sortinfo cvarsort='e' sf='prop'
tense='untensed' mood='indicative' prog='minus'
perf='minus'/&gt;&lt;sense wn='2' lexsn='5:00:00:ordinal:00'
wn\_lemma='first'/&gt;&lt;/node&gt;

The sense-annotated DMRS output is available
[here](https://sites.google.com/site/zpozen/clms-thesis)

There is also an updated dmrs.dtd and
[SemCoreMapping](/SemCoreMapping).csv: a mapping from each SC corpus
item to the annotated SemCor 3.0 concordance, context, and sentence
number.
