# ERG Lexical and Syntactic Rules

The grammar contains several types of rules, including inflectional and
derivational lexical rules, affixation rules for punctuation, and
syntactic constructions.

## Recent change of naming scheme

As of March 2010, the names of all rules in the ERG have been changed to
conform to the more consistent naming conventions described below.
Please note that this change means all pre-existing treebanks built with
the ERG will have to be converted before they can be used for treebank
updates with this new version of the ERG. Thanks to Andrew
[MacKinlay](/MacKinlay) for the Python script
replace-strings.py' to effect the conversion automatically, using the mapping file rulenames',
both found in the subdirectory \`util' in the ERG directory.

To convert a single file:

    python <path-to-erg>/util/replace-strings.py -s <path-to-erg>/util/rulenames <filename>

To convert all files in the current directory, recursively:

    find . -type f -print | xargs python <path-to-erg>/util/replace-strings.py -s <path-to-erg>/util/rulenames

## Names of rules

The names of the rules are assigned using the following three-field
template, with fields separated by an underscore:

|                   |             |           |
|-------------------|-------------|-----------|
| Daughter sequence | Annotations | Rule type |

The Daughter sequence field gives the sequence of one or two
constituents that comprise the sign, separated by a hyphen, using the
following abbreviations:

|      |                         |
|------|-------------------------|
| hd   | head                    |
| hdn  | nominal head            |
| nh   | non-head                |
| sb   | subject                 |
| sp   | specifier               |
| cmp  | complement              |
| aj   | adjunct                 |
| flr  | filler                  |
| mrk  | marker                  |
| np   | nominal phrase          |
| cl   | clause                  |
| vp   | verb phrase             |
| pp   | prepositional phrase    |
| n    | noun                    |
| v    | verb                    |
| j    | adjective               |
| r    | adverb                  |
| p    | preposition             |
| num  | number                  |
| prdp | predicative phrase      |
| jpr  | predicative adj phrase  |
| vpr  | predicative verb phrase |
| ppr  | predicative prep phrase |
| mnp  | measure noun phrase     |
| pct  | punctuation mark        |

The Annotations field provides a brief sketch of the distinguishing
properties of the rule.

The Rule type distinguishes among the broad classes of rules, using the
following suffixes:

|        |                                  |
|--------|----------------------------------|
| \_ilr  | orth-invariant inflectional rule |
| \_olr  | orth-changing inflectional rule  |
| \_dlr  | orth-invariant derivational rule |
| \_odlr | orth-changing derivation rule    |
| \_plr  | punctuation affixation rule      |
| \_c    | syntactic construction           |

The table below contains an exhaustive inventory of the rules used in
the ERG (as of its 1111 release):

## Complete inventory of ERG rules

|           |             |         |               |
|-----------|-------------|---------|---------------|
| Rule type | Annotations | Example | Old rule name |

|                |                                    |                  |                            |
|----------------|------------------------------------|------------------|----------------------------|
| n\_pl\_olr     | Plural noun with \|-s\| suffix     | cats             | plur\_noun\_orule          |
| n\_sg\_ilr     | Singular noun                      | cat              | sing\_noun\_irule          |
| n\_ms\_ilr     | Mass noun                          | rice             | mass\_noun\_irule          |
| n\_ms-cnt\_ilr | Mass or count noun                 | \[unknown noun\] | mass\_count\_irule         |
| n\_pl-cur\_ilr | Plural of currency noun: no \|-s\| | $                | plur\_numcomp\_noun\_irule |

|                  |                                   |             |                              |
|------------------|-----------------------------------|-------------|------------------------------|
| v\_3s-fin\_olr   | Third-singular present verb       | admires     | third\_sg\_fin\_verb\_orule  |
| v\_n3s-bse\_ilr  | Non-3sing or base form verb       | admire      | bse\_or\_non3sg\_verb\_irule |
| v\_pst\_olr      | Past tense verb                   | admired     | past\_verb\_orule            |
| v\_psp\_olr      | Past particple verb               | admired     | psp\_verb\_orule             |
| v\_prp\_olr      | Present participle verb           | admiring    | prp\_verb\_orule             |
| v\_prp-nf\_olr   | Present participle verb,nonformal | admirin     | prp\_verb\_nfl\_orule        |
|                  |                                   |             |                              |
| v\_pas\_odlr     | Passive verb                      | admired     | passive\_orule               |
| v\_pas-p\_odlr   | Prepositional passive verb        | referred to | prep\_passive\_orule         |
| v\_pas-p-t\_odlr | Prep. passive of trans. verb      | added to    | prep\_passive\_trans\_orule  |
| v\_pas-dat\_odlr | Passive of dative shift verb      | given       | dative\_passive\_orule       |
| v\_pas-cp\_odlr  | Passive of cp-complement verb     | said        | cp\_passive\_orule           |

|                       |                                  |                            |                               |
|-----------------------|----------------------------------|----------------------------|-------------------------------|
| v\_aux-sb-inv\_dlr    | Subject-auxiliary inversion      | Did they arrive?           | sailr                         |
| v\_aux-advadd\_dlr    | Addition of adverb as complement | They did not arrive.       | advadd                        |
| v\_aux-tag\_dlr       | Tag question auxiliary           | He arrived, didn't he?     | taglr                         |
| v\_aux-ell-ref\_dlr   | Elided VP compl, referentl subj  | He did.                    | vpellipsis\_ref\_lr           |
| v\_aux-ell-xpl\_dlr   | Elided VP compl, expletive subj  | It did.                    | vpellipsis\_expl\_lr          |
| v\_dat\_dlr           | Dative shift alternation         | They gave the book to him. | dative\_lr                    |
| v\_np-prtcl\_dlr      | Particle-NP reordering           | He looked the answer up.   | NP\_part\_lr                  |
| v\_inv-quot\_dlr      | Main verb inversion for quoting  | He left, said Kim.         | inv\_quote                    |
| v\_nger-intr\_dlr     | Nominal gerund of intrans verb   | Leaving was easy.          | intransng                     |
| v\_nger-pp\_dlr       | Nominal gerund of PP-comp verb   | Relying on Kim was wrong.  | intr\_pp\_ng                  |
| v\_nger-tr\_dlr       | Nominal gerund of trans verb     | The hiring of Kim was OK.  | transng                       |
| det\_prt-of-agr\_dlr  | Partitive NP, PP-of, num agrmt   | Some of us are ready.      | part\_ppof\_agr               |
| det\_prt-of-nagr\_dlr | Partitive NP, PP-of, no agrmt    | Each of us is ready        | part\_ppof\_noagr             |
| det\_prt-nocmp\_dlr   | Partitive NP, no PP complement   | Most arrived. part\_nocomp | part\_nocomp                  |
| n\_bipart\_dlr        | Relax bipartite constraint       | The scissors isn't sharp.  | bipart                        |
| n\_n-ed\_odlr         | Noun with \|-ed\| suffix as adj  | Long-eared sheep slept.    | noun\_adj\_orule              |
| v\_v-re\_dlr          | Verb with \|re-\| prefix         | He re-tied his shoe.       | re\_verb\_prefix              |
| v\_v-pre\_dlr         | Verb with \|pre-\| prefix        | He pre-signed the check.   | pre\_verb\_prefix             |
| v\_v-mis\_dlr         | Verb with \|mis-\| prefix        | He mis-tied his shoe.      | mis\_verb\_prefix             |
| v\_v-co\_dlr          | Verb with \|co-\| prefix         | He co-wrote the paper.     | co\_verb\_prefix              |
| n\_det-mnth\_dlr      | Month name as determiner         | July tenth arrived.        | monthdet                      |
| n\_det-wkdy\_dlr      | Weekday name as determiner       | We arrived Sunday morning. | weekdaydet                    |
| j\_n-minut\_dlr       | Integer as minute name           | Ten sixteen is too late.   | minute\_lr                    |
| j\_att\_dlr           | Attrib adj from trans pred adj   | A similar cat arrived.     | attr\_adj                     |
| v\_j-nb-intr\_dlr     | Attrib adj from intrans verb     | The sleeping cat stirred.  | attr\_adj\_verb\_part         |
| v\_j-nb-prp-tr\_dlr   | Attr adj from trans prp verb     | The admiring crowd ran.    | attr\_adj\_verb\_tr\_part     |
| v\_j-nb-pas-tr\_dlr   | Attr adj from trans passive verb | The hired consultant left. | attr\_adj\_verb\_psv\_part    |
| v\_j-nme-intr\_dlr    | Attr adj from intr verb, nme mod | The smiling Abrams won.    | attr\_verb\_part\_namemod     |
| v\_j-nme-tr\_dlr      | Attr adj from trns verb, nme mod | Our winning Abrams smiled. | attr\_verb\_part\_tr\_namemod |
| w\_italics\_dlr       | Italicized word made into NP     | Some say /windshield/.     | foreign\_wd                   |

|                     |                                  |        |                               |
|---------------------|----------------------------------|--------|-------------------------------|
| w\_period\_plr      | Period affixed to end of word    | cat.   | punct\_period\_orule          |
| w\_qmark\_plr       | Question mark affixed to word    | cat?   | punct\_qmark\_orule           |
| w\_qqmark\_plr      | Double question mark affixed     | cat??  | punct\_qqmark\_orule          |
| w\_qmark-bang\_plr  | Qmark and exclam point affixed   | cat?!  | punct\_qmark\_bang\_orule     |
| w\_comma\_plr       | Comma affixed                    | cat,   | punct\_comma\_orule           |
| w\_bang\_plr        | Exclamation point affixed        | cat!   | punct\_bang\_orule            |
| w\_semicol\_plr     | Semicolon affixed                | cat;   | punct\_semicol\_orule         |
| w\_rparen\_plr      | Right parenthesis affixed        | cat)   | punct\_rparen\_orule          |
| w\_comma-rp\_plr    | Comma wrongly before right paren | cat,)  | punct\_rp\_comma\_orule       |
| w\_lparen\_plr      | Left parenthesis prefixed        | (cat   | punct\_lparen\_orule          |
| w\_rbrack\_plr      | Right square bracket affixed     | cat\]  | punct\_rbracket\_orule        |
| w\_lbrack\_plr      | Left square bracket prefixed     | \[cat  | punct\_lbracket\_orule        |
| w\_dqright\_plr     | Double quote affixed to end      | cat"   | punct\_dqright\_orule         |
| w\_dqleft\_plr      | Double quote prefixed            | "cat   | punct\_dqleft\_orule          |
| w\_sqright\_plr     | Single quote affixed to end      | cat'   | punct\_sqright\_orule         |
| w\_sqleft\_plr      | Single quote prefixed            | 'cat   | punct\_sqleft\_orule          |
| w\_hyphen\_plr      | Hyphen affixed to end            | cat-   | punct\_hyphen\_orule          |
| w\_comma-nf\_plr    | Nonformal comma affixed          | cat,   | punct\_comma\_informal\_orule |
| w\_italright\_plr   | Italics mark \|iยฆ\| affixed     | catiยฆ | punct\_italright\_orule       |
| w\_italleft\_plr    | Italics mark \|ยฆi\| prefixed    | ยฆicat | punct\_italleft\_orule        |
| w\_drop-ileft\_plr  | Ignored italics mark affixed     | catiยฆ | punct\_drop\_ileft\_orule     |
| w\_drop-iright\_plr | Ignored italics mark prefixed    | catiยฆ | punct\_drop\_iright\_orule    |

|                       |                                           |                               |                               |
|-----------------------|-------------------------------------------|-------------------------------|-------------------------------|
| sb-hd\_mc\_c          | Head+subject, main clause                 | C arrived.                    | subjh                         |
| sb-hd\_nmc\_c         | Hd+subject, embedded clause               | B thought \[C arrived\].      | subjh\_nmc                    |
| sb-hd\_q\_c           | Hd+subj, in-situ WH                       | B ate what?                   | subjh-q                       |
| hd-cmp\_u\_c          | Hd+complement                             | B \[hired C\].                | hcomp                         |
| sp-hd\_n\_c           | Hd+specifier, nonhd = sem hd              | \[Every cat\] slept.          | hspec                         |
| sp-hd\_hc\_c          | Hd+specifier, hd = sem hd                 | The \[very old\] cat slept.   | hspechc                       |
| aj-hd\_scp\_c         | Hd+preceding scopal adjunct               | Probably B won.               | adjh\_s                       |
| aj-hd\_scp-xp\_c      | Hd+prec.scop.adj, VP head                 | B \[probably won\].           | adjh\_s\_xp                   |
| aj-hd\_scp-pr\_c      | Hd+pr.scop.adj, VP hd, prd pnct           | If C loses, B wins.           | adjh\_s\_pr                   |
| aj-hd\_int\_c         | Hd+prec.intersective adjunct              | B \[quickly left\].           | adjh\_i                       |
| aj-hd\_adjh\_c        | Hd+prec.int.adjnct, hd modified           | B \[quickly, quietly left\].  | adj\_adjh\_i                  |
| aj-hd\_int-inv\_c     | Hd+prec.int.adjnct, hd inverted           | On Tuesday, can you stay?     | adjh\_i\_inv                  |
| aj-hd\_int-rel\_c     | Hd+prec.int.adjnct, hd rel-vp             | which \[on Tuesday met Kim\]  | adjh\_i\_rel                  |
| hd-aj\_scp\_c         | Hd+following scopal adjunct               | B wins if C loses.            | hadj\_s\_npr                  |
| hd-aj\_scp-pr\_c      | Hd+foll.scop.adjnct, paird pnct           | B wins, if C loses.           | hadj\_s                       |
| hd-aj\_int-unsl\_c    | Hd+foll.int.adjct, no gap                 | B \[left quietly\].           | hadj\_i\_uns                  |
| hd-aj\_int-sl\_c      | Hd+foll.int.adjct, gap in adj             | That cafe, we \[dined in\].   | hadj\_i\_s                    |
| hd-aj\_vmod\_c        | Hd+foll.int.adjct, prec. NP cmp           | B \[saw here\] a big parade.  | vmod\_i                       |
| hd-aj\_vmod-s\_c      | Hd+foll.scop.adjct, prec. NP cmp          | B \[saw here\] a big parade.  | vmod\_s                       |
| aj-hdn\_norm\_c       | Nominal head + preceding adjnct           | The \[big cat\] slept.        | adjn                          |
| aj-hdn\_adjn\_c       | [NomHd](/NomHd)+prec.adj, hd pre-modified | The \[big old cat\] slept.    | adj\_adjn                     |
| hdn-aj\_rc\_c         | [NomHd](/NomHd)+following relative clause | The \[cat we chased\] ran.    | nadj\_rc                      |
| hdn-aj\_rc-pr\_c      | [NomHd](/NomHd)+foll.rel.cl, paired pnct  | A \[cat, which ran,\] fell.   | nadj\_rc\_pr                  |
| hdn-aj\_redrel\_c     | [NomHd](/NomHd)+foll.predicative phrase   | A \[cat in a tree\] fell.     | nadj\_rr                      |
| hdn-aj\_redrel-pr\_c  | [NomHd](/NomHd)+foll.prd.phr, paired pnct | A \[cat, in a tree,\] fell.   | nadj\_rr\_pr                  |
| cl\_rc-fin-nwh\_c     | Rel.clause from fin.S, no relpr           | The cat \[we chased\] ran.    | fin\_non\_wh\_rel             |
| cl\_rc-inf-nwh\_c     | Rel.cl. fr.infin VP, non-sb gap           | People \[to admire\] sang.    | inf\_non\_wh\_rel             |
| cl\_rc-inf-nwh-sb\_c  | Rel.cl. from infin VP, subj gap           | Dogs \[to chase cats\] run.   | inf\_non\_wh\_s\_rel          |
| cl\_rc-instr\_c       | Rel.cl. fr.inf.VP,no gap, instr           | Money \[to buy lunch\] fell.  | instr\_non\_wh\_rel           |
| vp\_rc-redrel\_c      | Rel.cl. from predicative VP               | Dogs \[chasing cats\] bark.   | red\_rel\_vp                  |
| hd\_optcmp\_c         | Head discharges optional compl            | B \[ate\] already.            | hoptcomp                      |
| hdn\_optcmp\_c        | [NomHd](/NomHd) discharges opt complement | The \[picture\] appeared.     | noptcomp                      |
| hd\_xcmp\_c           | Head extracts compl (to SLASH)            | Who does B \[admire\] now?    | extracomp                     |
| hd\_xsb-fin\_c        | Extract subject from finite hd            | Who do you think \[went?\]    | extrasubj\_f                  |
| hd\_xaj-int-vp\_c     | Extract int.adjunct from VP               | Here we \[stand.\]            | extradj\_i\_vp                |
| hd\_xaj-tmp\_c        | Extract temporal adjnct from VP           | the day we \[arrived\]        | extradj\_t                    |
| flr-hd\_nwh\_c        | Filler-head, non-wh filler                | Kim, we should hire.          | fillhead\_non\_wh             |
| flr-hd\_nwh-nc\_c     | Fill-head, non-wh, no comma               | Kim we should hire.           | fillhead\_non\_wh\_ig         |
| flr-hd\_wh-mc\_c      | Fill-head, wh non-subj, main cl           | Who did they hire?            | fillhead\_wh\_r               |
| flr-hd\_wh-mc-sb\_c   | Fill-head, wh subj, main cl               | Who left?                     | fillhead\_wh\_subj\_r         |
| flr-hd\_wh-nmc-fin\_c | Fill-head, wh, fin hd, embed cl           | B wondered \[who won.\]       | fillhead\_wh\_nr\_f           |
| flr-hd\_wh-nmc-inf\_c | Fill-head, wh, inf hd, embed cl           | B knew \[who to hire.\]       | fillhead\_wh\_nr\_i           |
| flr-hd\_rel-fin\_c    | Fill-head, finite, relative cls           | people \[who slept\]          | fillhead\_rel                 |
| flr-hd\_rel-inf\_c    | Fill-head, inf, relative cls              | people \[on whom to rely\]    | fillhead\_inf\_rel            |
| hd\_imp\_c            | Imperative clause from base VP            | Hire Browne!                  | imper                         |
| hd\_yesno\_c          | Yes-no question from inverted S           | Did B arrive?                 | yesno                         |
| hd\_inv-nwh\_c        | Inverted non-wh declarative cls           | Never \[has B won here.\]     | inv\_decl                     |
| hdn\_bnp\_c           | Bare noun phrase (no determiner)          | \[Cats\] sleep.               | bare\_np                      |
| hdn\_bnp-pn\_c        | Bare NP from proper name                  | \[Browne\] arrived.           | proper\_np                    |
| hdn\_bnp-num\_c       | Bare NP from number                       | \[42\] is even.               | num\_np                       |
| hdn\_bnp-qnt\_c       | NP from already-quantified dtr            | \[Some in Paris\] slept.      | bare\_npq                     |
| hdn\_bnp-sg-nmod\_c   | NP fr. detless bare sg N-N cpnd           | It was at \[eye level.\]      | n\_nmod\_np                   |
| hdn\_bnp-sg-jmod\_c   | NP fr. detless bare sg adj+noun           | It was at \[close range.\]    | n\_jmod\_np                   |
| hdn\_bnp-sg-nomod\_c  | NP fr. detless bare sg unmodfd            | It was within \[range.\]      | n\_nomod\_np                  |
| hdn\_bnp-vger\_c      | NP from verbal gerund                     | Hiring them was easy.         | bare\_vger                    |
| np-hdn\_cpd\_c        | Compound from proper-name+noun            | The \[IBM report\] arrived.   | np\_n\_cmpnd                  |
| np-hdn\_ttl-cpd\_c    | Compound from title+proper-name           | \[Professor Browne\] left.    | np\_title\_cmpnd              |
| np-hdn\_nme-cpd\_c    | Compound from two proper names            | \[Pat Browne\] left.          | np\_name\_cmpnd               |
| np-hdn\_num-cpd\_c    | Compound from noun+number                 | Do \[problem 6\] first.       | np\_num\_cmpnd                |
| np-hdn\_cty-cpd\_c    | Compound from city+state names            | \[Portland, Oregon\] grew.    | np\_city\_state               |
| n-hdn\_cpd\_c         | Compound from two normal nouns            | The \[guard dog\] barked.     | noun\_n\_cmpnd                |
| n-hdn\_j-n-cpd\_c     | Compound from noun+\[adj+noun\]           | kitchen heavy appliance       | noun\_adjn\_cmpnd             |
| n-hdn\_ttl-cpd\_c     | Compound from noun+posthd-title           | at Bygdin \[mountain lodge\]  | n\_ttl\_cmpnd                 |
| n-nh\_vorj-cpd\_c     | Compound from noun+verb-or-adj            | a \[snow-covered\] town       | n\_vora\_cmpnd                |
| n-nh\_j-cpd\_c        | Compound from noun+adj                    | a \[dog-friendly\] town       | n\_adj\_cmpnd                 |
| j-n\_n-ed\_c          | Adj-phr from adj + noun+ed                | the \[long eared\] dog        | n-adj\_mod                    |
| hdn-np\_app\_c        | Appositive NP from two NPs                | \[Joe the plumber\] spoke.    | appos\_npr                    |
| hdn-np\_app-pr\_c     | Appositive fr.two NPs, w/commas           | \[Joe, the plumber,\] spoke.  | appos                         |
| hdn-np\_app-idf\_c    | Appositive with indef.NP modifr           | \[Joe, a plumber,\] spoke.    | appos\_i                      |
| hdn-np\_app-idf-p\_c  | Appositive, indef.NP, parnthszd           | \[Joe (a plumber)\] spoke.    | appos\_i\_prn                 |
| hdn-np\_app-nbr\_c    | Appositive with N-bar modifier            | Kim, president of the PTA     | appos\_nbar                   |
| np\_adv\_c            | Modifier phrase from NP                   | B arrived \[this week.\]      | npadv                         |
| np\_adv-yr\_c         | Modifier phrase from year NP              | Jan. 11 \[2008\] arrived.     | npadv\_y                      |
| np\_adv-mnp\_c        | Modifier phrase from measure NP           | Markets fell \[50 points.\]   | npadv\_mnp                    |
| hdn\_np-num\_c        | NP from number                            | \[700 billion\] is too much.  | num\_noun                     |
| hdn\_num-seq\_c       | NP from sequence of numbers               | The number is \[48 205 53.\]  | num\_seq                      |
| hdn\_color\_c         | noun from color adjective                 | \[Red\] suits you.            | color\_noun                   |
| num-n\_mnp\_c         | Measure NP from number+noun               | A \[two liter\] jar broke.    | measure\_np                   |
| n-num\_mnp\_c         | Measure NP from meas-symbol+num           | We dislike \[$6\] fuel.       | meas\_np\_symb                |
| n\_mnp\_c             | Measure NP from bare noun                 | This road is \[miles\] long.  | bare\_meas\_np                |
| mnp\_deg\_c           | Degree phrase from measure NP             | Trees are \[5 meters\] tall.  | meas\_np\_deg                 |
| num\_det\_c           | Determiner from number                    | \[Ten cats\] slept.           | numdet                        |
| num\_prt-nc\_c        | Partitive NP fr.number, no cmp            | \[Six\] were sleeping.        | partnum\_nc                   |
| num\_prt-of\_c        | Partitive fr.number, of\_PP cmp           | \[Six\] of them slept.        | partnum\_of                   |
| num\_prt-det-nc\_c    | Partitive fr.det+number, no cmp           | \[These six\] slept.          | partnum\_n\_nc                |
| num\_prt-det-of\_c    | Partitive fr.det+num, of-PP cmp           | \[The first of them\] left.   | partnum\_n\_of                |
| np\_prt-poss\_c       | Partitive fr. possessive NP               | \[The cat's\] is empty.       | partnp                        |
| np-prdp\_vpmod\_c     | Modifier from pred.small clause           | We ran, \[Kim petrified\].    | np\_pred                      |
| np\_voc-post\_c       | Vocative modifier fr.NP, postmod          | Where are we, \[Kim?\]        | vocnp                         |
| np\_voc-pre\_c        | Vocative modifier, premod                 | \[Kim,\] where are we?        | vocnp\_l                      |
| cl\_np-wh\_c          | NP from WH clause                         | \[What he saw\] scared him.   | np\_wh\_s                     |
| vp\_cp-sb\_c          | VP requiring non-WH clausal subj          | That B won \[bothered C.\]    | cp\_subj                      |
| vp\_cp-sb-inf\_c      | VP requiring non-WH inf.cls subj          | For B to win \[bothered C.\]  | cp\_subj\_inf                 |
| vp\_np-ger\_c         | NP from verbal gerund                     | Winning money \[pleased C.\]  | vgerund                       |
| vp\_sbrd-prd-prp\_c   | Pred.subord phr from prp-VP               | Kim arrived, \[smiling.\]     | subconj\_prdp\_prp            |
| vp\_sbrd-prd-pas\_c   | Pred.subord phr from passive VP           | Kim arrived, \[inspired.\]    | subconj\_prdp\_pas            |
| vp\_sbrd-prd-aj\_c    | Pred.subord phr from adjctv phr           | Kim arrived, \[very happy.\]  | subconj\_prdp\_adj            |
| vp\_sbrd-prd-ell\_c   | Pred.subord phr, modfs ellip.VP           | Kim might, \[given time.\]    | subconj\_prdp\_ell            |
| j\_sbrd-pre\_c        | Pred.subord phr fr.adj, prehead           | \[Unhappy,\] we left.         | subconj\_ap                   |
| vp\_sbrd-pre\_c       | Pred.subord phr fr.VP, prehead            | \[Seeing Kim\] they left.     | subconj\_vp                   |
| vp\_sbrd-pre-lx\_c    | Pred.subord phr fr.lex VP, prehd          | \[Smiling,\] Kim arose.       | subconj\_vp\_lex              |
| hd-cl\_fr-rel\_c      | Free relative clause                      | We run whenever Kim runs.     | freerel\_fin                  |
| mrk-nh\_evnt\_c       | Marker + event-based complement           | B sang \[and danced.\]        | hmarkev                       |
| mrk-nh\_cl\_c         | Marker + clause                           | B sang \[and C danced.\]      | hmarkcl                       |
| mrk-nh\_ajlex\_c      | Marker + lexical adjective                | Old \[and young\] cats ran.   | hmarkal                       |
| mrk-nh\_nom\_c        | Marker + NP                               | Cats \[and some dogs\] ran.   | hmarknom                      |
| mrk-nh\_n\_c          | Marker + N-bar                            | Every cat \[and dog\] ran.    | hmarkn                        |
| mrk-nh\_atom\_c       | Paired marker + phrase                    | \[Both B\] and C arrived.     | hmarkatom                     |
| vp-vp\_crd-fin-t\_c   | Conjnd VP, fin, top                       | B \[sees C and chases D.\]    | vp\_coord\_fin\_top           |
| vp-vp\_crd-fin-m\_c   | Conjnd VP, fin, mid                       | B rose, \[sang, & chased D.\] | vp\_coord\_fin\_mid           |
| vp-vp\_crd-fin-im\_c  | Conjnd VP, fin, mid, no comma             | B rose \[sang & chased D.\]   | vp\_coord\_fin\_mid\_ig       |
| vp-vp\_crd-nfin-t\_c  | Conjnd VP, nonfin, top                    | B'll \[see C and chase D.\]   | vp\_coord\_nonfin\_top        |
| vp-vp\_crd-nfin-m\_c  | Conjnd VP, nonfin, mid                    | B'll rise, \[sing, & see D.\] | vp\_coord\_nonfin\_mid        |
| vp-vp\_crd-nfin-im\_c | Conjnd VP, nonfin, mid, no comma          | B'll rise \[sing & see D.\]   | vp\_coord\_nonfin\_mid\_ig    |
| v-v\_crd-fin-ncj\_c   | Conjnd V,VP, fin, no conjunctn            | B \[sees C, chases D.\]       | v\_coord\_fin\_top\_noconj    |
| cl-cl\_crd-t\_c       | Conjoined clauses, non-int, top           | B sang and C danced.          | s\_coord\_top                 |
| cl-cl\_crd-int-t\_c   | Conjnd clauses, interrog, top             | Who sang and who danced?      | s\_coord\_int\_top            |
| cl-cl\_crd-m\_c       | Conjoined clauses, mid                    | B sang, \[C ran, & D sat.\]   | s\_coord\_mid                 |
| cl-cl\_crd-im\_c      | Conjoined clauses, no cma, mid            | B sang, \[C ran & D sat.\]    | s\_coord\_mid\_ig             |
| cl-cl\_crd-rc-t\_c    | Conjoined relative clauses                | people \[who fly & who run\]  | rc\_coord\_top                |
| pp-pp\_crd-t\_c       | Conjnd PP, top                            | B is \[in Paris and at work\] | pp\_coord\_top                |
| pp-pp\_crd-m\_c       | Conjnd PP, mid                            | B's \[here, in P, & at work\] | pp\_coord\_mid                |
| pp-pp\_crd-im\_c      | Conjnd PP, mid, no comma                  | B's \[here, in P & at work\]  | pp\_coord\_mid\_ig            |
| r-r\_crd-t\_c         | Conjoined adjectve phrases, top           | \[old and young\] cats        | adv\_coord\_top               |
| r-r\_crd-m\_c         | Conjoined adjectve phrases, mid           | big, \[old, and sad\] cats    | adv\_coord\_mid               |
| r-r\_crd-im\_c        | Conjoined APs, no comma, mid              | big, \[old and sad\] cats     | adv\_coord\_mid\_ig           |
| np-np\_crd-t\_c       | Conjoined noun phrases, top               | \[The cat and the dog\] ran.  | np\_coord\_top                |
| np-np\_crd-i-t\_c     | Conjoined accus-case pro and NP           | \[Me and Kim\] left.          | np\_coord\_top\_ig1           |
| np-np\_crd-i2-t\_c    | Conjoined NP and accus-case pro           | \[Kim and me\] left.          | np\_coord\_top\_ig2           |
| np-np\_crd-i3-t\_c    | Conjoined NP and nom-case pro             | B saw \[Kim and I\].          | np\_coord\_top\_ig3           |
| np-np\_crd-m\_c       | Conjoined noun phrases, mid               | Kim, \[Pat, and Tom\] ran.    | np\_coord\_mid                |
| np-np\_crd-im\_c      | Conjoined NPs, no comma, mid              | Kim, \[Pat and Tom\] ran.     | np\_coord\_mid\_ig            |
| np-np\_crd-nc-t\_c    | Conjoined NPs, no comma, top              | Buy \[tapes, films.\]         | np\_coord\_top\_noconj        |
| np-np\_crd-nc-m\_c    | Conjoined NPs, no comma, mid              | Buy books, \[tapes, films.\]  | np\_coord\_mid\_noconj        |
| n-n\_crd-nc-m\_c      | Conjoined nouns, no comma, mid            | Buy a book, \[tape, film.\]   | n\_coord\_mid\_noconj         |
| n-n\_crd-t\_c         | Conjnd Ns, sym agr, div, top              | The \[cats and dogs\] ran.    | n\_coord\_top                 |
| n-n\_crd-2-t\_c       | Conjnd Ns, sym agr, nondiv, top           | The \[cat and dog\] ran.      | n\_coord\_top\_2              |
| n-n\_crd-3-t\_c       | Conjnd Ns, single referent, top           | My \[friend and guide\] ran.  | n\_coord\_top\_3              |
| n-n\_crd-m\_c         | Conjoined N-bars, mid                     | No cat, \[dog, or rat\] ran.  | n\_coord\_mid                 |
| n-n\_crd-im\_c        | Conjoined N-bars, no comma, mid           | No cat, \[dog or rat\] ran.   | n\_coord\_mid\_ig             |
| n-n\_crd-asym-t\_c    | Conjnd Ns, asym agr, sg+pl, top           | The \[cat and dogs\] ran.     | n\_coord\_asym\_top           |
| n-n\_crd-asym2-t\_c   | Conjnd Ns, asym agr, pl+sg, top           | The \[cats and dog\] ran.     | n\_coord\_asym\_top2          |
| n-j\_crd-t\_c         | Conjoined noun +adjective                 | \[marble and wooden\] stairs  | noun\_adj\_coord\_top         |
| j-n\_crd-t\_c         | Conjoined adjective + noun                | \[wooden and marble\] stairs  | adj\_noun\_coord\_top         |
| j-j\_crd-att-t\_c     | Conjnd attrib adjectives, top             | the \[old and young\] cats    | adj\_attr\_coord\_top         |
| j-j\_crd-prd-t\_c     | Conjnd pred adjs, top                     | B is \[young and tall\].      | adj\_pred\_coord\_top         |
| j-j\_crd-prd-m\_c     | Conjnd pred adjs, mid                     | B is old, \[big, and tall\].  | adj\_pred\_coord\_mid         |
| j-j\_crd-prd-im\_c    | Conjnd pred adjs, no comma, mid           | B is old, \[big and tall\].   | adj\_pred\_coord\_mid\_ig     |
| jpr-jpr\_crd-t\_c     | Conjnd subord prd phr, adj, top           | B ran, \[happy but tired.\]   | ap\_predp\_coord\_top         |
| jpr-jpr\_crd-m\_c     | Conjnd subord prd phr, adj, mid           | B ran, hot, \[fit, and low\]  | ap\_predp\_coord\_mid         |
| jpr-jpr\_crd-im\_c    | Conjnd sbrd phr, adj,no-cma, mid          | B ran, hot, \[fit and low.\]  | ap\_predp\_coord\_mid\_ig     |
| jpr-vpr\_crd-t\_c     | Conjnd sbrd prd phr, adj,V, top           | B ran, \[happy and freed.\]   | ap\_vp\_predp\_coord\_top     |
| jpr-vpr\_crd-m\_c     | Conjnd sbrd prd phr, adj,V, mid           | B ran, hot, \[fit, and lit.\] | ap\_vp\_predp\_coord\_mid     |
| jpr-vpr\_crd-im\_c    | Conjnd sbd phr, adj,V,no-cma, mid         | B ran, hot, \[fit and lit.\]  | ap\_vp\_predp\_coord\_mid\_ig |
| vppr-vppr\_crd-t\_c   | Conjnd subord prd phr, VP, top            | B ran, \[feared and loved.\]  | vp\_predp\_coord\_top         |
| vppr-vppr\_crd-m\_c   | Conjnd subord prd phr, VP, mid            | B ran, torn, \[bent, & cut\]  | vp\_predp\_coord\_mid         |
| vppr-vppr\_crd-im\_c  | Conjnd sbrd phr, VP, no-cma, mid          | B ran, torn, \[bent & cut.\]  | vp\_predp\_coord\_mid\_ig     |
| vpr-vpr\_crd-t\_c     | Conjnd sbrd phr, V, onecomp, top          | B ran, \[seeing & doing X.\]  | v\_predp\_coord\_top          |
| vpr-vpr\_crd-m\_c     | Conjnd sbrd phr, V, onecomp, mid          | B Vd, Xng, \[Yng, & doing X\] | v\_predp\_coord\_mid          |
| vpr-vpr\_crd-im\_c    | Conjnd sbrd phr, V, no-cma, mid           | B Vd, Xng, \[Yng & doing X.\] | v\_predp\_coord\_mid\_ig      |
| ppr-ppr\_crd-t\_c     | Conjnd sbrd prd phr, PP+XP, top           | B ran, \[in Rome but lost.\]  | pp\_predp\_coord\_top         |
| ppr-ppr\_crd-m\_c     | Conjnd sbrd prd phr, PP+XP, mid           | B ran, sad, \[in R, & lost\]  | pp\_predp\_coord\_mid         |
| ppr-ppr\_crd-im\_c    | Conjnd sbrd PP+XP, no-cma, mid            | B ran, sad, \[in R & lost\]   | pp\_predp\_coord\_mid\_ig     |
| hd-hd\_rnr\_c         | Right-node raising                        | B is under or replaced by C   | rnr                           |
| np\_frg\_c            | Fragment NP                               | The cat.                      | frag\_np                      |
| np\_nb-frg\_c         | Fragment N-bar                            | Angry cat.                    | frag\_nbar                    |
| pp\_frg\_c            | Fragment PP                               | In Paris.                     | frag\_pp\_i                   |
| j\_frg\_c             | Fragment adjective phrase                 | Angry at dogs.                | frag\_adj                     |
| r\_scp-frg\_c         | Fragment scopal adverb phrase             | Probably.                     | frag\_adv                     |
| r\_int-frg\_c         | Fragment intersective adverb              | Quietly.                      | frag\_int\_adv                |
| r\_dsc-frg\_c         | Fragment discourse adverb                 | Yes.                          | frag\_dadv                    |
| r\_cl-frg\_c          | Fragment clausal adverb                   | Because we left.              | frag\_cl\_adv                 |
| cl\_cnj-frg\_c        | Fragment clause with conjunctn            | And Kim stayed.               | frag\_s\_conj                 |
| vp\_fin-frg\_c        | Fragment finite VP                        | Chases cats.                  | frag\_vp                      |
| vp\_nfin-frg\_c       | Fragment nonfinite VP                     | To chase cats.                | frag\_vp\_nonfin              |
| cl\_cp-frg\_c         | Fragment embedded clause                  | That it chases cats.          | frag\_sbar                    |
| cl\_rel-frg\_c        | Fragment relative cluase                  | Which we assumed.             | frag\_relcl                   |
| aj-np\_frg\_c         | Fragment scopal modifier + NP             | Probably Browne.              | frag\_l\_mod\_np              |
| aj-np\_int-frg\_c     | Fragment intersctv modif + NP             | On Tuesday, the cat.          | frag\_l\_mod\_i\_np           |
| aj-pp\_frg\_c         | Fragment scopal modif + PP                | Probably in Paris.            | frag\_l\_mod\_pp              |
| aj-r\_frg\_c          | Fragment scopal mod + adverbial           | Maybe, if we can.             | frag\_l\_mod\_adv             |
| np-aj\_frg\_c         | Fragment NP + scopal modifier             | The cats, probably.           | frag\_r\_mod\_np              |
| np-aj\_rorp-frg\_c    | Fragment NP + PP or intsctv adv           | Many problems afterwards.     | frag\_r\_mod\_np\_i           |
| np-aj\_j-frg\_c       | Fragment NP + adjective phrase            | Pizza ready.                  | frag\_r\_mod\_np\_a           |
| nb-aj\_frg\_c         | Fragment N-bar + scopal modif             | Cat : a feline.               | frag\_r\_mod\_nbar            |
| pp-aj\_frg\_c         | Fragment PP + scopal modifier             | In Paris before we left.      | frag\_r\_mod\_s\_pp           |
| j-aj\_frg\_c          | Fragment adjectv + scopal modif           | Unhappy if they leave.        | frag\_r\_mod\_ap              |
| hdn-cl\_prnth\_c      | [NomHd](/NomHd) + parenthetical clause    | \[Cats (they snore)\] slept.  | paren\_float\_s               |
| hdn-n\_prnth\_c       | [NomHd](/NomHd) + parenthetical N-bar     | \[Some guy (democrat)\] ran.  | paren\_float\_n               |
| hdn-cl\_dsh\_c        | [NomHd](/NomHd) + dash-marked clause      | \[Cats - they snore - \] ran. | dash\_float\_s                |
| hd-pct\_c             | Head + punctuation token                  | B \[arrived -\] C left.       | punct\_hinit                  |
| cl-cl\_runon\_c       | Run-on sentence w/two clauses             | B arrived; C left.            | runon\_s                      |
| cl-cl\_runon-cma\_c   | Run-on sentence, comma-joined             | B arrived, C left.            | runon\_sc                     |
| cl-np\_runon\_c       | Run-on sentence fr.clause + NP            | B arrived; disaster.          | runon\_np                     |
| cl-np\_runon-prn\_c   | Run-on S fr.clause + parenth NP           | B arrived (disaster).         | runon\_np\_p                  |
| w-w\_fw-seq-m\_c      | Seq. of italic/foreign wds, mid           | \[amo amas\] amat             | fw\_seq\_l                    |
| w-w\_fw-seq-t\_c      | NP fr.seq.of italic/foreign wds           | \[\[amo amas\] amat\]         | fw\_seq\_r                    |
