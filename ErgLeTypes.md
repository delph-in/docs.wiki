# ERG Lexical Types

Each lexical entry in the ERG is assigned to exactly one (leaf) lexical
type, which determines most of its properties. These leaf types
themselves inherit their properties from the full hierarchy of types
defined in the ERG, but only the leaf types and those identified in the
SEM-I (semantic interface) should be relevant for external applications.

## Names of types

As of the renaming in July 2006, all leaf types have names consisting of
three or four fields, as follows, each separated by an underscore:

|                |             |                        |      |
|----------------|-------------|------------------------|------|
| Part-of-Speech | Complements | (optional) Annotations | "le" |

The Part-of-Speech field identifies the broad lexical category,
distinguishing e.g. verbs from nouns. Current values in this field
include only the following:

|     |                |
|-----|----------------|
| v   | verb           |
| n   | noun           |
| aj  | adjective      |
| av  | adverb         |
| p   | preposition    |
| pp  | prep phrase    |
| d   | determiner     |
| c   | conjunction    |
| cm  | complementizer |
| x   | miscellaneous  |
| pt  | punctuation    |

The second field identifies the ordered sequence of complements which
this type selects for, with each complement identified by a category
abbreviation drawn from the following inventory, and with a hyphen used
to separate multiple complement identifiers. Lexical types that do not
select for any complements indicate this with a single hyphen in this
field. Complements marked with an asterisk ("\*") are optional, but note
that for brevity not all optional complements are so marked. The order
of complements is taken to be the unmarked order.

|        |                                                                |
|--------|----------------------------------------------------------------|
| np     | noun phrase, no longer obligatorily awaiting a specifier       |
| vp     | verb phrase, not yet subject-saturated                         |
| cp     | sentential complement, with or without an overt complementizer |
| pp     | prepositional phrase, complement-saturated                     |
| ap     | adjective phrase                                               |
| prd    | predicative phrase, including VP, AP, PP                       |
| p      | particle, semantically empty                                   |
| it     | Expletive "it"                                                 |
| nb     | nominal phrase, not yet specifier-saturated                    |
| adv    | adverb phrase                                                  |
| vpslnp | verb phrase containing an NP gap                               |
| xp     | underspecified category                                        |

The third field, which is optional, provides annotations of the
finer-grained distinctions among types with the same part-of-speech and
complement selection. These annotations are briefly illuminated in the
middle field of the table of all types below.

The last field is always simply the suffix "le" to avoid name space
conflicts, and to support regular-expression searches within the grammar
source files.

As an example, the lexical type name "v\_np-cp\_q\_le" indicates that
verbs of this type select for two obligatory complements (a noun phrase
and a sentential complement), and the "q" annotation in the third field
is a mnemonic that the sentential complement must be an embedded
question. As a second example, the type name "aj\_pp-vp\_i-it\_le" is
for adjectives like "tough" which select for two complements (a
prepositional phrase and a verb phrase) as well as an expletive "it"
subject.

The table below contains the exhaustive listing of all leaf lexical
types defined for the ERG, along with a brief description of the name
annotations, and example sentences employing a lexical entry from each
type. Note that a large number of the lexical types for closed-class
words are only instantiated by one or two lexical entries, but are
necessitated by the design decision to restrict the number of attributes
which a lexical entry can idiosyncratically constrain, in order to
reduce table size when storing the lexicon in a relational database.

## Complete inventory of ERG lexical types

|     |
|-----|
|     |

------------------------------------------------------------------------

\|\|

------------------------------------------------------------------------

\|\|

------------------------------------------------------------------------

\|\|

|         |             |         |
|---------|-------------|---------|
| LE type | Annotations | Example |
|         |             |         |

------------------------------------------------------------------------

\|\|

------------------------------------------------------------------------

\|\|

------------------------------------------------------------------------

\|\|

|                         |                                  |                            |
|-------------------------|----------------------------------|----------------------------|
| v\_-\_it\_le            | It-subj                          | It rains.                  |
| v\_vp\_it\_le           | It-subj, Comps: VP (inf)         | It sufficed to wait.       |
| v\_cp\_le               | Cmps S (fin, +/-Q, opt cmplzr)   | B proved (that) C won.     |
| v\_cp\_comp\_le         | Cmps S (fin, +/-Q, obl cmplzr)   | B didn't mind that C won.  |
| v\_cp\_fin-inf\_le      | Cmps S (fin/inf, +/-Q)           | B forgot whether to jump.  |
| v\_cp\_fin-inf-q\_le    | Cmps S (fin/inf, +Q)             | B wonders whether to jump. |
| v\_cp\_prop\_le         | Cmps S (fin/inf, -Q, opt cmplzr) | B hoped (that) C won.      |
| v\_cp\_comp-prop\_le    | Cmps S (fin, -Q, obl cmplzr)     | B resented that C won.     |
| v\_cp\_like\_le         | Cmps S (fin, -!, 'like' cmplzr)  | B looked like she won.     |
| v\_np-cp\_le            | Cmps NP,S (fin, +/-Q)            | B informed C that D won.   |
| v\_np\*-cp\_le          | Cmps NP,S (fin, +/-Q)            | B warned (C) that D won.   |
| v\_np-cp\_q\_le         | Cmps NP,S (fin, +Q)              | B asked C whether D won.   |
| v\_np-cp\_prop\_le      | Cmps NP,S (fin, -Q)              | B persuaded C that D won.  |
| v\_np-cp\_fin-inf\_le   | Cmps NP,S (fin/inf, +/-Q)        | B told C whether to jump.  |
| v\_cp\_sbjnct\_le       | Cmps S (fin, subjunctive mood)   | B required that C be here. |
| v\_cp\_inf-only\_le     | Cmps S (inf, +/-Q)               | B waited for C to arrive.  |
| v\_vp\_seq\_le          | Cmps VP, s-equi                  | B intended to win.         |
| v\_prd\_seq\_le         | Cmps Pred-phr, s-equi            | B remained doubtful.       |
| v\_prd\_seq-idm\_le     | Cmps Pred-phr, s-equi, idiom     | B made sure that C won.    |
| v\_ap\_seq\_le          | Cmps Adj-phr, s-equi             | B proved competent.        |
| v\_pp\_seq\_le          | Cmps PP, s-equi                  | B wanted into the game.    |
| v\_pp\_seq-e\_le        | Cmps PP (sem empty), s-equi      | My battery shows as empty. |
| v\_vp\_seq-prp\_le      | Cmps VP (pres prtcpl), s-equi    | B loves playing chess.     |
| v\_vp\_seq-bse\_le      | Cmps VP (base form), s-equi      | B helped finish the paper. |
| v\_vp\_seq-go\_le       | Base form, Cmps VP (base) s-equi | B will go play chess.      |
| v\_vp\_seq-n3sg\_le     | Non-3sg, Cmps VP (base) s-equi   | We need not wait here.     |
| v\_p-vp\_ssr\_le        | Cmps Prtcl, VP (inf), s-raising  | B has yet to win.          |
| v\_vp\_seq-and\_le      | Pres n3sg, Cmps VP (and), s-equi | They try and find it.      |
| v\_vp\_seq-and-bse\_le  | Base form, Cmps VP (and), s-equi | B will try and find it.    |
| v\_vp\_seq-but\_le      | Base form, Cmps VP (but), s-equi | B couldn't help but win.   |
| v\_np-vp\_oeq\_le       | Cmps NP,VP (inf), o-equi         | B invited C to stay.       |
| v\_np-vp\_oeq-bse\_le   | Cmps NP,VP (base), o-equi        | B helped C win.            |
| v\_np-prd\_oeq\_le      | Cmps NP,Pred-phr, o-equi         | B proved C wrong.          |
| v\_np-ap\_oeq\_le       | Cmps NP,Adj-phr, o-equi          | B imagined C taller.       |
| v\_np-prd\_oeq-ntr\_le  | Cmps NP,Prd-phr, o-equi, no psv  | B wanted C ready.          |
| v\_np-vpslnp\_oeq\_le   | Cmps NP and VP/NP, o-equi        | B had C to talk to.        |
| v\_np-vp\_oeq-from\_le  | Cmps NP,VP (prprt, from), o-equi | B excused C from playing.  |
| v\_np-vp\_aeq-ntr\_le   | Cmps NP,VP (inf), a-equi, no psv | B promised C to win.       |
| v\_np-vp\_aeq\_le       | Cmps NP,VP (inf), a-equi         | B used C to reach D.       |
| v\_np-vp\_aeq-noel\_le  | Cmps NP,VP (inf), a-equi, no ell | B took an hour to win.     |
| v\_np-vp\_aeq-prp\_le   | Cmps NP,VP (prprt), a-equi       | B had trouble sleeping.    |
| v\_p-vp\_seq\_le        | Cmps Prtcl,VP, s-equi            | B turned out to be wrong.  |
| v\_p-vp\_prp\_le        | Cmps Prtcl,VP                    | B kept on winning.         |
| v\_p-cp\_le             | Cmps Prtcl,S(fin, +/-Q, opt cmp) | B found out (that) C won.  |
| v\_p-vp\_oeq\_le        | Cmps Prtcl,VP, o-equi            | B geared up C to win.      |
| v\_pp-vp\_oeq\_le       | Cmps PP(sel),VP, o-equi          | B appealed to C to win.    |
| v\_it-pp-vp\_oeq\_le    | Cmps Expl-it,PP,VP, o-equi       | B left it to C to hire D.  |
| v\_pp-vp\_seq\_le       | Cmps PP,VP, s-equi               | B arranged with C to stay. |
| v\_it-pp-vp\_seq\_le    | Cmps Expl-it,PP,VP s-equi        | B arranged it with C to X. |
| v\_np-cp\_it-s\_le      | It-subj, Cmps NP,S(fin/inf)      | It bothered B that C won.  |
| v\_np-np-cp\_it-s\_le   | It-subj, Cmps NP,NP,S(fin/inf)   | It cost B $5 for C to go.  |
| v\_np-np-vp\_it-s\_le   | It-subj, Cmps NP,NP,VP           | It took B an hour to go.   |
| v\_np-np\*-vp\_it-s\_le | It-subj, Cmps NP,(NP),VP         | It cost B ($5) to go.      |
| v\_pp\*-cp\_it-s\_le    | It-subj, Cmps (PP),S(fin)        | It seems to B that K won.  |
| v\_pp-cp\_it-s\_le      | It-subj, Cmps PP,S(fin)          | It occurred to B to look.  |
| v\_pp\*-cp\_like\_le    | It-subj, Cmps (PP),S(like)       | It felt (to :sunglasses:   |
| v\_pp\*-cp\_unsp\_le    | It-subj, Cmps (PP),S(+/-Q)       | It mattered whether S won. |
| v\_p-cp\_it-s\_le       | It-subj, Cmps Prtcl,S            | It turned out that S won.  |
| v\_cp\_it-s\_le         | It-subj, Cmps S                  | It followed that S won.    |
| v\_vp\_it-s\_le         | It-subj, Cmps VP                 | It doesn't pay to grumble. |
| v\_np-np-cp\_le         | Cmps NP,NP,S                     | B bet C $5 that S won.     |
| v\_pp\*-cp\_le          | Cmps PP(sel, opt),S(fin/inf)     | B said to C that D won.    |
| v\_pp-cp\_le            | Cmps PP(sel, obl),S(fin/inf)     | B meant by C that D won.   |
| v\_pp-cp\_fin\_le       | Cmps PP(sel, opt),S(fin)         | B joked to C that D won.   |
| v\_pp-it-cp\_le         | Cmps PP(sel,expl-it),S(fin)      | B saw to it that C won.    |
| v\_np-vp\_sor-ntr\_le   | Cmps NP,VP, s-o-raising, no psv  | B wanted it to rain.       |
| v\_np-vp\_sor\_le       | Cmps NP,VP, s-o-raising          | B expected it to rain.     |
| v\_np-vp\_bse\_le       | Cmps NP,VP(bse), s-o-raising     | B heard it rain.           |
| v\_np-prd\_sor\_le      | Cmps NP,Adj, s-o-raising         | The smog made it cloudy.   |
| v\_np-np\_le            | Cmps NP(obl),NP(obl), dative alt | B gave C the book.         |
| v\_np\*-np\*\_le        | Cmps NP(opt),NP(opt), dative alt | B paid C the money.        |
| v\_np-np\_only\_le      | Cmps NP(obl),NP(obl), no dat alt | B declared C the winner.   |
| v\_np\*-np\*\_only\_le  | Cmps NP(opt),NP(opt), no dat alt | B asked C the question.    |
| v\_np-np\_idm\_le       | Cmps NP(obl),NP(obl), idiom      | B called it quits.         |
| v\_pp\*-pp\*\_le        | Cmps PP(opt),PP(opt)             | B lied to C about D.       |
| v\_pp-pp\_le            | Cmps PP(obl),PP(obl)             | B ranged from C to D.      |
| v\_pp-pp-e\_le          | Cmps PP(obl),PP(sel,obl)         | B reported on C to D.      |
| v\_np\*-pp\*-ppto\_le   | Cmps NP(opt),PP(sel,opt),PP(to)  | B changed C from D to E.   |
| v\_np-pp\*-ppto\_le     | Cmps NP(obl),PP(sel,opt),PP(to)  | B converted C from D to E. |
| v\_np\*-pp\*-ppfor\_le  | Cmps NP(opt),PP(sel,opt),PP(for) | B converted C from D to E. |
| v\_pp\_e\_le            | Cmps PP(sel,obl)                 | B looked after C.          |
| v\_np-pp\_e\_le         | Cmps NP(obl),PP(sel.obl)         | B compared C with D.       |
| v\_np\*-pp\_e\_le       | Cmps NP(opt),PP(sel,obl)         | B separated C from D.      |
| v\_np-pp\*\_e\_le       | Cmps NP(obl),PP(sel,opt)         | B stripped C of D.         |
| v\_np-pp\*\_e-imp\_le   | Cmps NP(obl),PP(sel,opt), imper  | Thank you for D.           |
| v\_np-pp\_e-idm\_le     | Cmps NP(obl),PP(sel,obl), idiom  | B took care of C.          |
| v\_np-pp\*\_e-idm\_le   | Cmps NP(obl),PP(sel,opt), idiom  | B lost sight of C.         |
| v\_np-pp\_e-ntr\_le     | Cmps NP(obl),PP(sel,obl), no psv | B interested C in D.       |
| v\_it-cp\_le            | Cmps Expl-it,S(fin,+/-Q)         | B prefers it if C wins.    |
| v\_it-cp\_prop\_le      | Cmps Expl-it,S(fin,-Q)           | B took it that C won.      |
| v\_it-prd\_le           | Cmps Expl-it,Pred-phr            | B made it clear that C won |
| v\_np\_le               | Cmps NP(obl)                     | B chased C.                |
| v\_np\*\_le             | Cmps NP(opt)                     | B cleaned the room.        |
| v\_np\*\_nfin\_le       | Cmps NP(opt), nonfin             | B should beware C.         |
| v\_np\_noger\_le        | Cmps NP(obl,nongerund)           | B continued the tour.      |
| v\_np\_noarg3\_le       | Cmps NP(obl), only two args      | B took the book.           |
| v\_nb\_le               | Cmps Nbar(obl,pred nom)          | B became president.        |
| v\_pp\_e-nfin\_le       | Cmps NP(obl), nonfin             | B should beware of C.      |
| v\_pp\_e-idm\_le        | Cmps NP(obl), idiom              | B came into being.         |
| v\_np-pp\_le            | Cmps NP(obl),PP(obl)             | B named C after D.         |
| v\_np-pp\_prop\_le      | Cmps NP(obl),PP(obl), state rslt | B put C on D.              |
| v\_np-pp\_nmod\_le      | Cmps NP(obl),PP(obl, nmodifier)  | We change our mind about C |
| v\_np-pp\_oeq-as\_le    | Cmps NP(obl),PP(obl,as), o-equi  | B classifies C as D.       |
| v\_np\_ntr\_le          | Cmps NP(obl), no psv             | B remains C.               |
| v\_np\*\_ntr\_le        | Cmps NP(opt), no psv             | B promised C.              |
| v\_np\_id\_le           | Cmps NP(opt), become             | B became C.                |
| v\_nb\_idm\_le          | Cmps Nbar(obl), idiom            | B stood guard.             |
| v\_np-pp\_seq-as\_le    | Cmps NP(obl),PP(obl,as), s-equi  | B struck C as without D.   |
| v\_p\_le                | Cmps Prtcl                       | B turned up.               |
| v\_p\_3only\_le         | Cmps Prtcl, subj 3per            | Something is going on.     |
| v\_p-np\_le             | Cmps Prtcl,NP(obl), order alt    | B picked up the book.      |
| v\_np-p\_le             | Cmps NP(obl),Prtcl, no order alt | We will see you around.    |
| v\_p-prd\_le            | Cmps Prtcl,Pred-phr              | B ended up sick.           |
| v\_p-pp\_le             | Cmps Prtcl,PP(obl)               | B caught up on C.          |
| v\_p-pp\_e\_le          | Cmps Prtcl,PP(obl,sel)           | B ran out of C.            |
| v\_p-pp\*\_e\_le        | Cmps Prtcl,PP(opt,sel)           | B heard back from C.       |
| v\_p-np-pp\_to\_le      | Cmps Prtcl,NP(obl),PP(obl,to)    | B made out the check to C. |
| v\_p-np-pp\_for\_le     | Cmps Prtcl,NP(obl),PP(obl,for)   | B traded in B for C.       |
| v\_p-np-pp\_from\_le    | Cmps Prtcl,NP(obl),PP(obl,from)  | B separated out C from D.  |
| v\_np-p-np\_le          | Cmps NP,Prtcl,NP                 | B gave C back the book.    |
| v\_pp\_arg\_le          | Cmps PP, argmt coercion          | B suggested on Monday.     |
| v\_pp\_le               | Cmps PP(obl)                     | The cat felt like a dog.   |
| v\_pp\*\_dir\_le        | Cmps PP(opt,dir)                 | B crept into the room.     |
| v\_pp\_dir\_le          | Cmps PP(obl,dir)                 | B slipped into the room.   |
| v\_pp\*\_le             | Cmps PP(opt)                     | B starred in C             |
| v\_pp\_unacc\_le        | Cmps PP(obl), unacc              | The seed grew into a tree. |
| v\_vp\_ssr\_le          | Cmps VP(inf), s-s-rais           | There failed to be a link. |
| v\_vp\_ssr-prp\_le      | Cmps VP(prp), s-s-rais           | It finished raining.       |
| v\_vp\_ssr-nimp\_le     | Cmps VP(inf), s-s-rais, no imper | There tend to be problems. |
| v\_ap\_ssr\_le          | Cmps AP, s-s-rais                | It turned cloudy.          |
| v\_pp-vp\_ssr\_le       | Cmps PP(opt),VP(inf), s-s-rais   | It seems to B to be windy. |
| v\_ap-pp\_seq\_le       | Cmps AP,PP(opt), s-equi          | B sounded good to C.       |
| v\_pp-pp\_seq\_le       | Cmps PP(like),PP(opt), s-equi    | B sounded like C to D.     |
| v\_prd-pp\_seq\_le      | Cmps Pred-phr,PP(opt), s-equi    | B seemed good to C.        |
| v\_ap-pp\_about\_le     | Cmps AP,PP(about, sel), s-equi   | B felt good about C.       |
| v\_np-pp\_to\_le        | Cmps NP(obl),PP(obl,to,sel)      | B attributed C to D.       |
| v\_np-pp\*\_to\_le      | Cmps NP(obl),PP(opt,to,sel)      | B converted C to D.        |
| v\_np\*-pp\_to\_le      | Cmps NP(opt),PP(obl,to,sel)      | B added C to D.            |
| v\_np\*-pp\*\_to\_le    | Cmps NP(opt),PP(opt,to,sel)      | B explained C to D.        |
| v\_-\_unacc\_le         | No cmps, unaccusative            | The plate gleamed.         |
| v\_-\_le                | No cmps, unergative              | B arose.                   |
| v\_-\_imp\_le           | No cmps, unergative, imper only  | Begone!                    |
| v\_-\_bse\_le           | No cmps, base form only          | That will do.              |
| v\_np\_poss\_le         | Cmps NP, only have               | B has C.                   |
| v\_np\_got\_le          | Cmps NP, only got                | B got C.                   |
| v\_prd\_got\_le         | Cmps Pred-phr, only got          | B got ready.               |
| v\_cp\_rkey-bse\_le     | Cmps S, embedded subj tag, base  | I'll suppose C can, can he |
| v\_cp\_rkey-3sg\_le     | Cmps S, embedded subj tag, 3sing | B supposes C can, can't he |
| v\_cp\_rkey-n3sg\_le    | Cmps S, embedded subj tag, non3s | We suppose C can, can't he |
| v\_cp\_rkey-pst\_le     | Cmps S, embedded subj tag, past  | I supposed C is, isn't he  |
| v\_cp\_rkey-prp\_le     | Cmps S, embedded subj tag, prp   | I'm supposing C is, is he  |
| v\_cp\_rkey-psp\_le     | Cmps S, embedded subj tag, psp   | I've supposed C is, is he  |
| v\_adv\_le              | Cmps Adv-phr                     | B did badly.               |
| v\_vp\_sorb-psv\_le     | Cmps VP(inf), psv, s-o-rais      | B was made to arrive.      |
| v\_-\_psv\_le           | No cmps, psv                     | B was born.                |
| v\_-\_psv-neg\_le       | No cmps, psv, neg semantics      | B was unevaluated.         |
| v\_np\_thr-s\_le        | Cmps NP, expl-there subj         | There existed many dogs.   |
| v\_-\_qt-top\_le        | No cmps, S-initial quote         | "I won," B said.           |
| v\_np\_qt-inv\_le       | Cmps NP, S-initial quote         | "I won," said B.           |
| v\_cp\_qt\_le           | Cmps S(quote)                    | B said "I won".            |
| v\_np\_locinv\_mv\_le   | Cmps NP, loc inversion           | In the room stood a clock. |
| v\_np\_locinv-is\_le    | Cmps NP, loc inversion, aux is   | In the room is a clock.    |
| v\_np\_locinv-are\_le   | Cmps NP, loc inversion, aux are  | In the room are clocks.    |
| v\_np\_locinv-was\_le   | Cmps NP, loc inversion, aux was  | In the room was a clock.   |
| v\_np\_locinv-were\_le  | Cmps NP, loc inversion, aux were | In the room were clocks.   |
| v\_np\*\_bse-unk\_le    | Cmps NP(opt), generic unk, bse   | B can unk-verb.            |
| v\_np\*\_pr-3s-unk\_le  | Cmps NP(opt), generic unk, 3sing | B unk-verbs.               |
| v\_np\*\_pr-n3s-unk\_le | Cmps NP(opt), generic unk, non3s | We unk-verb.               |
| v\_np\*\_pa-unk\_le     | Cmps NP(opt), generic unk, past  | We unk-verbed.             |
| v\_np\*\_psp-unk\_le    | Cmps NP(opt), generic unk, psp   | We have unk-verbed.        |
| v\_np\*\_prp-unk\_le    | Cmps NP(opt), generic unk, prp   | We are unk-verbing.        |
| v\_vp\_will-p\_le       | Cmps VP(bse), aux, pos           | B will sing.               |
| v\_vp\_will-p-cx\_le    | Cmps VP(bse), aux, pos contract  | B'll sing.                 |
| v\_vp\_will-n\_le       | Cmps VP(bse), aux, neg contract  | B won't sing.              |
| v\_vp\_will-n-niv\_le   | Cmps VP(bse), aux, neg c, no inv | B'll not sing.             |
| v\_vp\_wld-p\_le        | Cmps VP(bse), aux, pos           | B would sing.              |
| v\_vp\_wld-p-cx\_le     | Cmps VP(bse), aux, pos contract  | B'd sing.                  |
| v\_vp\_wld-n\_le        | Cmps VP(bse), aux, neg contract  | B wouldn't sing.           |
| v\_vp\_wld-n-niv\_le    | Cmps VP(bse), aux, neg c, no inv | B'd not sing.              |
| v\_vp\_mdl-p\_le        | Cmps VP(bse), modal, pos         | B can sing.                |
| v\_vp\_mdl-p-niv\_le    | Cmps VP(bse), modal, pos, no inv | B better go.               |
| v\_vp\_mdl-p-sv\_le     | Cmps VP(bse), modal, pos, sbjctv | B might sing.              |
| v\_vp\_mdl-p-unsp\_le   | Cmps VP(bse), modal, pos,unsp md | B could sing.              |
| v\_vp\_oght-p\_le       | Cmps VP(inf), modal, pos         | B ought to sing.           |
| v\_vp\_oght-p-pst\_le   | Cmps VP(inf), modal, pos, past   | B used to sing.            |
| v\_vp\_qsmd\_le         | Cmps VP(inf), quasi-modal        | B is going sing.           |
| v\_vp\_qsmd-psp\_le     | Cmps VP(inf), quasi-modal, psp   | B has got to sing.         |
| v\_vp\_qsmd-bse\_le     | Cmps VP(bse), quasi-modal        | B is gonna sing.           |
| v\_vp\_mdl-n\_le        | Cmps VP(bse), modal, neg-cntrct  | B mustn't sing.            |
| v\_vp\_mdl-n-niv\_le    | Cmps VP(bse), modal,neg-c,no inv | B'd better not sing.       |
| v\_vp\_mdl-n-sv\_le     | Cmps VP(bse), modal, neg-c       | B shouldn't sing.          |
| v\_vp\_mdl-n-unsp\_le   | Cmps VP(bse), mdl, neg-c,unsp md | B couldn't sing.           |
| v\_vp\_oght-n\_le       | Cmps VP(inf), modal, neg-c       | B oughtn't to sing.        |
| v\_vp\_does\_le         | Cmps VP(bse), do, pres 3sg       | B does not sing.           |
| v\_vp\_do-f\_le         | Cmps VP(bse), do, pres non3sg    | We do not sing.            |
| v\_vp\_did\_le          | Cmps VP(bse), do, past           | B did not sing.            |
| v\_vp\_did-n\_le        | Cmps VP(bse), do, neg-c, past    | B didn't sing.             |
| v\_vp\_does-n\_le       | Cmps VP(bse), do, neg-c, pres3sg | B didn't sing.             |
| v\_vp\_do-f-n\_le       | Cmps VP(bse), do, neg-c,pr n3sg  | We don't sing.             |
| v\_vp\_have-prp\_le     | Cmps VP(psp), have, prp          | Having sung, B left.       |
| v\_vp\_have-bse\_le     | Cmps VP(psp), have, bse          | B will have sung.          |
| v\_vp\_have-bse-cx\_le  | Cmps VP(psp), have, bse, contr   | We would've sung.          |
| v\_vp\_has\_le          | Cmps VP(psp), have, 3sg          | B has sung.                |
| v\_vp\_has-cx\_le       | Cmps VP(psp), have, 3sg, contr   | B's sung.                  |
| v\_vp\_have-f\_le       | Cmps VP(psp), have, n3sg         | We have sung.              |
| v\_vp\_have-f-cx\_le    | Cmps VP(psp), have, n3sg, contr  | We've sung.                |
| v\_vp\_had-sv\_le       | Cmps VP(psp), have, subjtv       | If we had sung, B would've |
| v\_vp\_had\_le          | Cmps VP(psp), have, past         | B had sung.                |
| v\_vp\_had-cx\_le       | Cmps VP(psp), have, past, contr  | B'd sung already.          |
| v\_vp\_has-n\_le        | Cmps VP(psp), have, 3sg, neg-c   | B hasn't sung.             |
| v\_vp\_has-n-niv\_le    | Cmps VP(psp), have,3sg,ng-c,ninv | B's not been here.         |
| v\_vp\_have-f-n\_le     | Cmps VP(psp), have, n3sg, neg-c  | We haven't sung.           |
| v\_vp\_have-n-niv\_le   | Cmps VP(psp), have,n3sg,ngc,ninv | We've not been here.       |
| v\_vp\_had-n\_le        | Cmps VP(psp), have, past, neg-c  | B hadn't sung.             |
| v\_vp\_had-n-niv\_le    | Cmps VP(psp), have,past,ngc,ninv | B'd not sung yet.          |
| v\_vp\_had-n-sv\_le     | Cmps VP(psp), have, subjtv,neg-c | If we hadn't sung, B'd've  |
| v\_vp\_shld-of\_le      | Cmps VP(psp), should-of          | B should of sung.          |
| v\_vp\_lets-imp\_le     | Cmps VP(bse), imper              | Let's sing.                |
| v\_vp\_dont-imp\_le     | Cmps VP(bse), imper, neg         | Don't sing.                |
| v\_prd\_be\_le          | Cmps Pred-phr, be, bse           | B will be ready.           |
| v\_prd\_being\_le       | Cmps Pred-phr, be, prp           | B is being silly.          |
| v\_prd\_been\_le        | Cmps Pred-phr, be, psp           | B has been ready.          |
| v\_prd\_am\_le          | Cmps Pred-phr, be, pr1sg         | I am ready.                |
| v\_prd\_am-cx\_le       | Cmps Pred-phr, be, pr1sg, contr  | I'm ready.                 |
| v\_prd\_is\_le          | Cmps Pred-phr, be, pr3sg         | B is ready.                |
| v\_prd\_is-cx\_le       | Cmps Pred-phr, be, pr3sg, contr  | B's ready.                 |
| v\_prd\_are\_le         | Cmps Pred-phr, be, pr n3sg       | We are ready.              |
| v\_prd\_are-cx\_le      | Cmps Pred-phr, be, pr n3sg,contr | We're ready.               |
| v\_prd\_was\_le         | Cmps Pred-phr, be, past, sg      | B was ready.               |
| v\_prd\_was-sv\_le      | Cmps Pred-phr, be, subjcv, sg    | If B was ready, C would be |
| v\_prd\_wre\_le         | Cmps Pred-phr, be, past, plural  | We were ready.             |
| v\_prd\_wre-sv\_le      | Cmps Pred-phr, be, subjcv, plur  | If we were ready, C'd be.  |
| v\_prd\_am-n\_le        | Cmps Pred-phr, be, pr1sg,ngc,inv | Aren't I ready?            |
| v\_prd\_am-n-niv\_le    | Cmps Pred-phr, be,pr1sg,ngc,ninv | I'm not ready.             |
| v\_prd\_is-n\_le        | Cmps Pred-phr, be, pr3sg, contr  | B isn't ready.             |
| v\_prd\_is-n-niv\_le    | Cmps Pred-phr, be,pr3s,cntr,ninv | B's not ready.             |
| v\_prd\_are-n\_le       | Cmps Pred-phr, be, prn3sg, contr | We aren't ready.           |
| v\_prd\_are-n-niv\_le   | Cmps Pred-phr, be,prn3s,ctr,ninv | We're not ready.           |
| v\_prd\_was-n\_le       | Cmps Pred-phr, be, pastsg, ngc   | B wasn't ready.            |
| v\_prd\_was-n-sv\_le    | Cmps Pred-phr, be, subjcv,sg,ngc | If B wasn't ready, C'd be. |
| v\_prd\_wre-n\_le       | Cmps Pred-phr, be, pastpl, ngc   | We weren't ready.          |
| v\_prd\_wre-n-sv\_le    | Cmps Pred-phr, be, subjcv,pl,ngc | If we weren't, C'd be.     |
| v\_np\_be\_le           | Cmps NP, be, bse                 | B will be C.               |
| v\_np\_being\_le        | Cmps NP, be, prp                 | B is being C.              |
| v\_np\_been\_le         | Cmps NP, be, psp                 | B has been C.              |
| v\_np\_am\_le           | Cmps NP, be, pr1sg               | I am C.                    |
| v\_np\_am-cx\_le        | Cmps NP, be, pr1sg, contr        | I'm C.                     |
| v\_np\_is\_le           | Cmps NP, be, pr3sg               | B is C.                    |
| v\_np\_is-cx\_le        | Cmps NP, be, pr3sg, contr        | B's C.                     |
| v\_np\_are\_le          | Cmps NP, be, pr n3sg             | We are C                   |
| v\_np\_are-cx\_le       | Cmps NP, be, pr n3sg,contr       | We're C.                   |
| v\_np\_was\_le          | Cmps NP, be, past, sg            | B was C.                   |
| v\_np\_was-sv\_le       | Cmps NP, be, subjct, sg          | If B was C, D would be.    |
| v\_np\_wre\_le          | Cmps NP, be, past, plural        | We were C.                 |
| v\_np\_wre-sv\_le       | Cmps NP, be, subjct, plur        | If we were C, D'd be.      |
| v\_np\_am-n\_le         | Cmps NP, be, pr1sg,ngc,inv       | Aren't I C?                |
| v\_np\_am-n-niv\_le     | Cmps NP, be,pr1sg,ngc,ninv       | I'm not C.                 |
| v\_np\_is-n\_le         | Cmps NP, be, pr3sg, contr        | B isn't C.                 |
| v\_np\_is-n-niv\_le     | Cmps NP, be,pr3s,cntr,ninv       | B's not C.                 |
| v\_np\_are-n\_le        | Cmps NP, be, prn3sg, contr       | We aren't C.               |
| v\_np\_are-n-niv\_le    | Cmps NP, be,prn3s,ctr,ninv       | We're not C.               |
| v\_np\_was-n\_le        | Cmps NP, be, pastsg, ngc         | B wasn't C.                |
| v\_np\_was-n-sv\_le     | Cmps NP, be, subjct,sg,ngc       | If B wasn't C, D'd be.     |
| v\_np\_wre-n\_le        | Cmps NP, be, pastpl, ngc         | We weren't C.              |
| v\_np\_wre-n-sv\_le     | Cmps NP, be, subjct,pl,ngc       | If we weren't, C'd be.xo   |
| v\_cp\_be\_le           | Cmps S, be, bse                  | The plan'll be that C wins |
| v\_cp\_being\_le        | Cmps S, be, prp                  | The plan being C won, I do |
| v\_cp\_been\_le         | Cmps S, be, psp                  | The plan'd been that C won |
| v\_cp\_is\_le           | Cmps S, be, pr3sg                | The plan is that C won.    |
| v\_cp\_is-cx\_le        | Cmps S, be, pr3sg, contr         | The plan's that C won.     |
| v\_cp\_are\_le          | Cmps S, be, pr n3sg              | The plans are that C wins. |
| v\_cp\_was\_le          | Cmps S, be, past, sg             | The plan was that C won.   |
| v\_cp\_was-sv\_le       | Cmps S, be, subjct, sg           | If the plan was S, D would |
| v\_cp\_wre\_le          | Cmps S, be, past, plural         | The plans were that C won. |
| v\_cp\_wre-sv\_le       | Cmps S, be, subjct, plur         | If plans were S, D'd be.   |
| v\_cp\_is-n\_le         | Cmps S, be, pr3sg, contr         | The plan isn't that S.     |
| v\_cp\_is-n-niv\_le     | Cmps S, be,pr3s,cntr,ninv        | The plan's not that S.     |
| v\_cp\_are-n\_le        | Cmps S, be, prn3sg, contr        | The plans aren't that S.   |
| v\_cp\_was-n\_le        | Cmps S, be, pastsg, ngc          | The plan wasn't that S.    |
| v\_cp\_was-n-sv\_le     | Cmps S, be, subjct,sg,ngc        | If the plan wasn't S, C is |
| v\_cp\_wre-n\_le        | Cmps S, be, pastpl, ngc          | The plans weren't that S.  |
| v\_cp\_wre-n-sv\_le     | Cmps S, be, subjct,pl,ngc        | If plans weren't, C'd go.  |
| v\_np-xp\_be\_le        | Cmps NP,Prd-p, be,ex-s,bse       | There will be music.       |
| v\_np-xp\_being\_le     | Cmps NP,Prd-p, be,ex-s,prp       | There being music, C went. |
| v\_np-xp\_been\_le      | Cmps NP,Prd-p, be,ex-s,psp       | There has been music.      |
| v\_np-xp\_is\_le        | Cmps NP,Prd-p, be,ex-s,prsg      | There is music.            |
| v\_np-xp\_are\_le       | Cmps NP,Prd-p, be,ex-s,prpl      | There are songs.           |
| v\_np-xp\_is-pl\_le     | Cmps NP,Prd-p, be,ex-s ispl      | There is music and food.   |
| v\_np-xp\_was\_le       | Cmps NP,Prd-p, be,ex-s,ptsg      | There was music.           |
| v\_np-xp\_was-sv\_le    | Cmps NP,Prd-p, be,ex-s,svsg      | If there was food, we'd go |
| v\_np-xp\_wre\_le       | Cmps NP,Prd-p, be,ex-s,ptpl      | There were songs.          |
| v\_np-xp\_wre-sv\_le    | Cmps NP,Prd-p, be,ex-s,svpl      | If there were ice, we'd go |
| v\_np-xp\_is-cx\_le     | Cmps NP,Prd-p, be,ex-s,prsg,cntr | There's music.             |
| v\_np-xp\_is-n\_le      | Cmps NP,Prd-p, be,ex-s,prsg,n-cr | There isn't music.         |
| v\_np-xp\_is-n-niv\_le  | Cmps NP,Prd-p, be,ex-s,prsg,n,nv | There's not any music.     |
| v\_np-xp\_are-n\_le     | Cmps NP,Prd-p, be,ex-s,prpl,n-cr | There aren't songs.        |
| v\_np-xp\_was-n\_le     | Cmps NP,Prd-p, be,ex-s,ptsg,n-cr | There wasn't music.        |
| v\_np-xp\_was-n-sv\_le  | Cmps NP,Prd-p, be,ex-s,sbsg,n-cr | If there wasn't C, we'd go |
| v\_np-xp\_wre-n\_le     | Cmps NP,Prd-p, be,ex-s,ptpl,n-cr | There weren't any songs.   |
| v\_np-xp\_wre-n-sv\_le  | Cmps NP,Prd-p, be,ex-s,sbpl,n-cr | If there weren't C, B'd go |
| v\_np-rc\_be\_le        | Cmps NP,Relcl, be,ex-s,bse       | It will be C who wins.     |
| v\_np-rc\_being\_le     | Cmps NP,Relcl, be,ex-s,prp       | It being C who won, D lost |
| v\_np-rc\_been\_le      | Cmps NP,Relcl, be,ex-s,psp       | It has been C who wins.    |
| v\_np-rc\_is\_le        | Cmps NP,Relcl, be,ex-s,prsg      | It is C who wins.          |
| v\_np-rc\_was\_le       | Cmps NP,Relcl, be,ex-s,ptsg      | It was C who won.          |
| v\_np-rc\_was-sv\_le    | Cmps NP,Relcl, be,ex-s,sbsg      | If it was C who is, B'd go |
| v\_np-rc\_is-cx\_le     | Cmps NP,Relcl, be,ex-s,pr,cntr   | It's C who wins.           |
| v\_np-rc\_is-n\_le      | Cmps NP,Relcl, be,ex-s,pr,n-cr   | It isn't C who wins.       |
| v\_np-rc\_was-n\_le     | Cmps NP,Relcl, be,ex-s,pt,n-cr   | It wasn't C who won.       |
| v\_np-rc\_was-n-sv\_le  | Cmps NP,Relcl, be,ex-s,sbsg,n-cr | If it wasn't C who is, B'd |
| n\_-\_c\_le             | Intransitive count noun (icn)    | The dog barked.            |
| n\_-\_c-nocnh\_le       | Icn, excl nonhd in n-n           | B bought a classic.        |
| n\_-\_c-nochd\_le       | Icn, excl head in n-n            | The next arrived.          |
| n\_-\_c-ns\_le          | Icn, underspec ARG0.SORT         | The goal was to win.       |
| n\_-\_c-br\_le          | Icn, no det, free mod            | We spoke in order.         |
| n\_-\_c-brn\_le         | Icn, no det, obl mod by n        | B was at eye level.        |
| n\_-\_c-brn\*\_le       | Icn, no det, opt mod by n        | B was on vacation.         |
| n\_-\_c-brj\_le         | Icn, no det, obl mod by adj      | B was on course.           |
| n\_-\_c-brj\*\_le       | Icn, no det, opt mod by adj      | B was in view.             |
| n\_-\_c-brnj\_le        | Icn, no det, obl mod by n,j      | B went at great expense.   |
| n\_-\_c-brno\_le        | Icn, no det, no mod              | B was in line.             |
| n\_-\_c-br-idm\_le      | Icn, no det, idiomatic           | B took part.               |
| n\_-\_c-poss\_le        | Icn, oblig poss det ('own')      | Our own won.               |
| n\_-\_c-day\_le         | Temporal noun - day              | B won on a weekday.        |
| n\_-\_c-hour\_le        | Temporal noun - hour             | B will win in a moment.    |
| n\_-\_c-ssn\_le         | Temporal noun - season           | B will sing this season.   |
| n\_-\_c-sg\_le          | Icn, singular only               | B's grasp was strong.      |
| n\_-\_c-nm\_le          | Icn, named                       | B read the Iliad.          |
| n\_-\_c-nm-pd\_le       | Icn, named, end in period        | B visited the U.S.         |
| n\_-\_c-unk\_le         | Icn for unknown nouns            | B bought an unk-noun.      |
| n\_pp\_c\_le            | Common noun with PP complement   | B has an incentive to win. |
| n\_pp\_c-of-brn\_le     | Cn with detless of-PP            | That kind of horse wins.   |
| n\_pp\_c-obl\_le        | Cn with oblig PP comp            | B has a policy on dogs.    |
| n\_pp\_c-ns-obl\_le     | Cn, oblig PP, unmarked sort      | The rest of it arrived.    |
| n\_pp\_c-of\_le         | Cn, PP-of                        | B's the winner of the race |
| n\_pp\_c-ns-of\_le      | Cn, PP-of, unmarked sort         | The network of sites won.  |
| n\_pp\_c-nt-of\_le      | Cn, PP-of, non-temporal          | We got a meeting of chiefs |
| n\_pp\_c-of-obl\_le     | Cn, oblig PP-of                  | B used a myriad of colors. |
| n\_-\_c-meas\_le        | Icn, measure noun                | Ten meters is enough.      |
| n\_-\_c-meas-nocnh\_le  | Icn, measure, excl nonhd in n-n  | Ten some is enough.        |
| n\_pp\_c-pl-of\_le      | Cn, PP-of, place noun            | This is a place of study.  |
| n\_pp\_c-ns\_le         | Cn, PP comp, no sort             | The idea was to win.       |
| n\_pp\_c-mod-of\_le     | Cn, PP-of, can modify            | B fell that way.           |
| n\_pp\_c-nocnh-of\_le   | Cn, PP-of, excl nonhd in n-n     | This make of cars is good. |
| n\_pp-pp\_c\_le         | Cn, two PP comps                 | Gifts of B to C are rare.  |
| n\_pp\_c-day\_le        | Temporal noun - day, PP comp     | B arrived the day C won.   |
| n\_pp\_c-t-of-nb\_le    | Temporal noun, detless PP-of     | The time of day was clear. |
| n\_-\_c-min\_le         | Temp noun - minute               | B arrives in ten minutes.  |
| n\_-\_c-nday\_le        | Temporal noun - nonday           | B won in the first hour.   |
| n\_-\_c-nday-pl\_le     | Temporal noun - nonday, plural   | B won in the first two hrs |
| n\_-\_c-year\_le        | Temporal noun - year             | B won in that year.        |
| n\_-\_c-dow\_le         | Temporal noun - day of week      | B won on Monday.           |
| n\_-\_c-month\_le       | Temporal noun - month            | B won in January.          |
| n\_vp\_c\_le            | Cn, VP comp                      | B has the ability to win.  |
| n\_cp\_c-fin\_le        | Cn, finite CP comp               | The fact that B fell irks. |
| n\_cp\_c-optc\_le       | Cn, finite CP comp, opt cmplzer  | B has a feeling C fell.    |
| n\_cp\_c-mod\_le        | Cn, cp comp, can modify          | B fell the way C did.      |
| n\_cp\_c-bse\_le        | Cn, base form CP comp            | B's wish that C be in irks |
| n\_cp\_c-inf\_le        | Cn, inf CP comp                  | Procedures for C to go won |
| n\_cp\_mc-fin\_le       | Mass-count, fin CP comp          | B got proof that C won.    |
| n\_np\_c\_le            | Cn, NP comp                      | The hotel B collapsed.     |
| n\_nb\_c\_le            | Cn, nbar comp ('term')           | B knew the term ace.       |
| n\_nb\_c-qt\_le         | Cn, nbar quoted ('term')         | B knew the term "ace".     |
| n\_-\_c-cur\_le         | Icn, currency                    | The price was $100.        |
| n\_-\_c-cur-gen\_le     | Icn, currency, generics          | The price was US$100.      |
| n\_-\_m\_le             | Intranstive mass noun (imn)      | Dignity is desirable.      |
| n\_-\_mc\_le            | Intrans noun, underspec mss-cnt  | B feared disaster.         |
| n\_-\_mc-ns\_le         | Intr mc, no sort                 | B's intent was that C won. |
| n\_-\_mc-time\_le       | Intr mc, temporal                | B fell that time.          |
| n\_pp\_m\_le            | Mass, PP comp                    | Love of candy is common.   |
| n\_pp\_m-obl\_le        | Mass, oblig PP comp              | Love for candy is common.  |
| n\_pp\_m-brn\_le        | Mass, detless PP comp            | B has status as leader.    |
| n\_pp\_mc\_le           | Mass-count (mc), PP comp         | B has a desire for candy.  |
| n\_pp\_mc-obl\_le       | Mc, oblig PP comp                | B has experience with cats |
| n\_pp\_mc-of\_le        | Mc, PP-of comp                   | Loss of memory is common.  |
| n\_pp\_mc-of-ns\_le     | Mc, PP-of comp, no sort          | Invention of ice was easy. |
| n\_pp\_mc-for\_le       | Mc, PP-for comp                  | B found reasons for cats.  |
| n\_pp\_mc-to\_le        | Mc, PP-to comp                   | Shipment to China is easy. |
| n\_pp\_mc-in\_le        | Mc, PP-in comp                   | Interest in cats is rare.  |
| n\_-\_m-nocnh\_le       | Mass, excl nonhd in n-n          | Some slack would be nice.  |
| n\_-\_m-kind\_le        | Mass, kind                       | B hunted bear.             |
| n\_-\_mc-col\_le        | Mc, color names                  | B prefers red.             |
| n\_-\_c-pl\_le          | Icn, plur only                   | Cattle grazed.             |
| n\_-\_c-pl-cpd\_le      | Icn, plur, compound non-hd only  | B hired a systems analyst. |
| n\_-\_c-pl-nocnh\_le    | Icn, plur, excl nonhd in n-n     | B hunted in the woods.     |
| n\_-\_c-pl-idm\_le      | Icn, plur, idiom                 | B kept tabs on C.          |
| n\_-\_c-pl-mwe\_le      | Icn, plur, multi-word            | B spent many euro's.       |
| n\_-\_c-pl-one\_le      | Icn, plur, ones                  | The ones B supported won.  |
| n\_-\_c-pl-num\_le      | Icn, plur, numbers               | Millions arrived.          |
| n\_-\_c-pl-num-ifl\_le  | Icn, plur, numbers, inflected    | The decadeersatz's passed. |
| n\_pp\_c-pl\_le         | Cn, plr, PP cmp                  | The people of Spain sang.  |
| n\_pp\_c-pl-crd\_le     | Cn, plr, PP cmp, card            | Millions of birds flew.    |
| n\_pp\_c-pl-obl\_le     | Cn, plr, oblig PP comp           | Others of them swam.       |
| n\_pp\_c-pl-sg\_le      | Cn, plr-sing, PP comp            | This kind of birds fly.    |
| n\_pp\_c-gr-of\_le      | Cn, group, PP-of comp            | A lot of birds fly.        |
| n\_pp\_m-gr-of\_le      | Mass, group, PP-of               | Plenty of birds fly.       |
| n\_pp\_mc-a-of\_le      | Partitive, agr w/PP-of           | Half of the birds fly.     |
| n\_pp\_mc-na-of\_le     | Partitive, no agr w/PP-of        | None of the birds flies.   |
| n\_pp\_mc-pl-na-of\_le  | Partitive, no agr w/PP-of        | Neither one of them flies. |
| n\_np\_mc-a\_le         | Partitive, agr w/NP comp         | B paid twice the price.    |
| n\_np\_mc-na\_le        | Partitive, no agr w/NP comp      | Both the birds flew.       |
| n\_-\_mc-prt\_le        | Partitive, no comp               | None flew.                 |
| n\_vp\_c-it\_le         | Cn, VP comp, it-subj             | It's a pleasure to sleep.  |
| n\_vp\_m-it\_le         | Mass, VP comp it-subj 'drudgery' | It is drudgery to do that. |
| n\_vpslnp\_c\_le        | Cn, VP/NP comp                   | Kim is a pleasure to mmet. |
| n\_-\_pn\_le            | Proper noun (pn)                 | Abrams arrived.            |
| n\_-\_pn-fem\_le        | Pn - feminine                    | Sara arrived.              |
| n\_-\_pn-msc\_le        | Pn - masculine                   | John arrived.              |
| n\_-\_pn-sg\_le         | Pn - singular only               | B speaks Norwegian.        |
| n\_-\_pn-pl\_le         | Pn - plural only                 | Rondane are in Norway.     |
| n\_-\_pn-city\_le       | Pn - city                        | B lives in Paris, France.  |
| n\_-\_pn-unk\_le        | Pn - unknowns                    | Literalpn arrived.         |
| n\_-\_pn-abb\_le        | Pn - abbrev.                     | B lives in NY.             |
| n\_-\_ad-pl\_le         | N, can modify, plur only         | B lives overseas.          |
| n\_-\_ad-pl-nprd\_le    | N, can modify, plur, non-pred    | B went home.               |
| n\_-\_ad-time\_le       | N, can modify, temporal          | B arrives today.           |
| n\_-\_ad-time-ns\_le    | N, can modify, temp, no sort     | B stayed until early today |
| n\_-\_ad-loc\_le        | N, can modify, location          | B slid downward.           |
| n\_-\_ad-acc\_le        | N, can modify, acc case only     | B slept there.             |
| n\_-\_ad-dir\_le        | N, can modify, directional       | B went west.               |
| n\_-\_ad-br\_le         | N, can modify, no spr            | B arrived then.            |
| n\_-\_ad-gr\_le         | N, can modify, gradable          | B stayed late.             |
| n\_-\_ad-gr-cmp\_le     | N, can modify, grad, compar      | B stayed longer.           |
| n\_-\_ad-gr-nm\_le      | N, can modify, grad, nom case    | B leaves soon.             |
| n\_-\_ad-gr-cmp-nm\_le  | N, can modify, grad, comp, nom   | B left sooner.             |
| n\_-\_ad-time-acc\_le   | N, can modify, temp, acc case    | B stayed awhile.           |
| n\_-\_ad-cmp\_le        | N, can modify, comparative       | B left earlier.            |
| n\_-\_ad-wh-pl\_le      | N, can modify, WH-place          | B wondered where C lived.  |
| n\_-\_ad-wh-tm\_le      | N, can modify, WH-time           | B wondered when C left.    |
| n\_-\_pr-na\_le         | Pronoun, no agreement            | Someone sings, don't they  |
| n\_-\_pr-he\_le         | Pronoun 'he'                     | He arrived.                |
| n\_-\_pr-she\_le        | Pronoun 'she'                    | She arrived.               |
| n\_-\_pr-her\_le        | Pronoun 'her'                    | B hired her.               |
| n\_-\_pr-him\_le        | Pronoun 'him'                    | B hired him.               |
| n\_-\_pr-i\_le          | Pronoun 'i'                      | I arrived.                 |
| n\_-\_pr-me\_le         | Pronoun 'me'                     | B hired me.                |
| n\_-\_pr-you\_le        | Pronoun 'you'                    | You arrived.               |
| n\_-\_pr-it\_le         | Pronoun 'it'                     | It arrived.                |
| n\_-\_pr-we\_le         | Pronoun 'we'                     | We arrived.                |
| n\_-\_pr-us\_le         | Pronoun 'us'                     | B hired us.                |
| n\_-\_pr-they\_le       | Pronoun 'they'                   | They arrived.              |
| n\_-\_pr-them\_le       | Pronoun 'them'                   | B hired them.              |
| n\_-\_pr-thou\_le       | Pronoun 'thou'                   | Thou must sleep.           |
| n\_-\_pr-thee\_le       | Pronoun 'thee                    | B hired thee.              |
| n\_-\_pr-1sg-na\_le     | Pronoun 'yours truly'            | Yours truly arrived.       |
| n\_-\_pr-one-anoth\_le  | Pronoun 'one another'            | People saw one another.    |
| n\_np\_pr-us\_le        | Pro with plur NP comp 'us'       | B saw us players.          |
| n\_np\_pr-we\_le        | Pro with plur NP comp 'we'       | We players arrived.        |
| n\_np\_pr-you\_le       | Pro with plur NP comp 'you'      | You players arrived.       |
| n\_-\_pr-herself\_le    | Reflexive pro 'herself'          | She saw herself.           |
| n\_-\_pr-himself\_le    | Reflexive pro 'himself'          | He saw himself.            |
| n\_-\_pr-itself\_le     | Reflexive pro 'itself'           | It saw itself.             |
| n\_-\_pr-myself\_le     | Reflexive pro 'myself'           | I saw myself.              |
| n\_-\_pr-ourslves\_le   | Reflexive pro 'ourselves'        | We saw ourselves           |
| n\_-\_pr-themslves\_le  | Reflexive pro 'themselves'       | They saw themselves.       |
| n\_-\_pr-yourslves\_le  | Reflexive pro 'yourselves'       | You saw yourselves.        |
| n\_-\_pr-yourself\_le   | Reflexive pro 'yourself'         | You saw yourself.          |
| n\_-\_pr-oneself\_le    | Reflexive pro 'oneself'          | One saw oneself.           |
| n\_-\_pr-recip\_le      | Reciprocal pronoun               | We saw each other.         |
| n\_-\_pr-hers\_le       | Possessive pro 'hers'            | Hers arrived.              |
| n\_-\_pr-his\_le        | Possessive pro 'his'             | His arrived.               |
| n\_-\_pr-its\_le        | Possessive pro 'its'             | Its has arrived.           |
| n\_-\_pr-mine\_le       | Possessive pro 'mine'            | Mine arrived.              |
| n\_-\_pr-ours\_le       | Possessive pro 'ours'            | Ours arrived.              |
| n\_-\_pr-theirs\_le     | Possessive pro 'theirs'          | Theirs arrived.            |
| n\_-\_pr-yours\_le      | Possessive pro 'yours'           | Yours arrived.             |
| n\_-\_pr-it-x\_le       | Expletive pro 'it'               | It rained.                 |
| n\_-\_pr-there-x\_le    | Expletive pro 'there'            | There are cats here.       |
| n\_-\_pr-wh\_le         | WH pro                           | B wondered who arrived.    |
| n\_-\_pr-wh-acc\_le     | WH pro, acc case                 | B wondered whom to hire.   |
| n\_-\_pr-rel-who\_le    | Relative pro 'who'               | Kids who sang danced.      |
| n\_-\_pr-rel-what\_le   | Relative pro 'what'              | Things what fell broke.    |
| n\_-\_pr-rel-acc\_le    | Relative pro, acc case           | Kids to whom B spoke sang. |
| n\_-\_pr-rel-nwh\_le    | Relative pro, non-WH             | Things that fell broke.    |
| n\_-\_pr-rel-ad\_le     | Relative pro, fills NP-adv gap   | Places that B went did.    |
| n\_-\_pr-rel-pl\_le     | Relative pro, place              | Places where B went did.   |
| n\_-\_pr-rel-tm\_le     | Relative pro, time               | Events when B sang did.    |
| n\_-\_pr-ad\_le         | Lexical det-n, can modify        | B lives somewhere.         |
| n\_-\_pr\_le            | Lexical det-n                    | Something fell.            |
| n\_-\_pr-one\_le        | Pronoun 'one'                    | One should sleep.          |
| n\_-\_pr-dei-sg\_le     | Deictic pro, sing                | This works.                |
| n\_-\_pr-dei-pl\_le     | Deictic pro, plur                | Those work.                |
| n\_pp\_pr-dei-3pl\_le   | Deictic pro, 'those of us who'   | Those of us who sang won.  |
| n\_-\_tt\_le            | Title noun                       | Professor B arrived.       |
| n\_-\_tt-abb\_le        | Title noun with CARG             | Ms. B arrived.             |
| n\_-\_tt-post\_le       | Title noun, follows head         | B street appeared.         |
| n\_-\_tt-num\_le        | Title noun, modifies integer hd  | Number ten won.            |
| n\_np\_x-to-y-sg\_le    | Diadic n 'to' (XtoY) -sg np cmp  | Berlin to Paris was quick. |
| n\_np\_x-to-y-pl\_le    | Diadic n 'to' (XtoY) -pl np cmp  | Thirty to fifty arrived.   |
| n\_nb\_x-to-y\_le       | Diad n 'to' (XtoY) - nbar cmp    | We met May 23 to 25.       |
| n\_-\_pr-fr\_le         | Free relative pro                | B did what C wanted.       |
| n\_-\_pr-fr-ever\_le    | Free relative pro -ever          | B did whatever C wanted.   |
| n\_-\_pr-fr-wh\_le      | Free relative 'wh'               | B won when C won.          |
| n\_-\_pr-fr-whever\_le  | Free relative 'wh-ever'          | B won whenever C won.      |
| n\_-\_pr-fr-part\_le    | Free rel partitive 'whichever'   | B won whichever cat C won. |
| n\_-\_cl-poss\_le       | Possessive NP clitic "'s"        | B's cat won.               |
| n\_-\_cl-poss-pl\_le    | Possessive NP clitic plural "'"  | The cats' owner won.       |
| n\_-\_cl-poss-pr\_le    | Possessive NP clitic - of Jones' | Abrams' cat won.           |
| n\_-\_cl-poss-nq\_le    | Possessive NP clitic no-quantif  | That cat of Browne's won.  |
| n\_-\_pn-hour\_le       | Named hour of day                | B won at noon.             |
| n\_-\_pn-hour-apx\_le   | Approximate named hour           | B won at eightish.         |
| n\_np\_pn-hour\_le      | Named hour with minute comp      | B won at clocktimeersatz.  |
| n\_-\_pn-mealtm\_le     | Mealtime noun                    | We met at breakfast.       |
| n\_-\_pn-yoc\_le        | Named year of century            | B won in '93.              |
| n\_-\_pn-dom-ord\_le    | Named day of month - ordinal     | B won on the tenth.        |
| n\_-\_pn-dom-card\_le   | Named day of month - cardinal    | B won on June 10.          |
| n\_-\_pn-dom-euro\_le   | Nmd day of month - europe - pre  | B won on 10 June.          |
| n\_-\_c-dpt\_le         | Icn, part of day                 | B won on Friday afternoon. |
| n\_pp\_c-dpt-sg-of\_le  | Cn, part-of day, sg, PP-of comp  | B won the night of the 2nd |
| n\_pp\_c-dpt-pl-of\_le  | Cn, part-of day, pl, PP-of comp  | Nights of May 10 and 11 do |
| n\_np\_pn-hol\_le       | Pn, holiday, NP comp (yoc)       | B won on Easter 1993.      |
| n\_-\_m-ssn\_le         | Mass, season name                | B won in winter.           |
| n\_-\_m-ssn-spr\_le     | Mass, season w/ oblig specifier  | B won in the winter.       |
| n\_np\_m-ssn\_le        | Mass, season, NP comp (yoc)      | B won in winter 1993.      |
| n\_-\_c-dpt-df-sg\_le   | Day part, sg, def                | B spent the night.         |
| n\_-\_c-dpt-df-pl\_le   | Day part, pl, def                | B spent the nights.        |
| n\_-\_meas\_le          | Meas NP, unknown, ersatz         | B is measnpersatz tall.    |
| n\_-\_c-sg-unk\_le      | Icn, unknown sing                | B won a noununk.           |
| n\_-\_m-unk\_le         | Mass, unknown                    | B won noununk.             |
| n\_-\_mc-unk\_le        | Mass-count, unknown              | B won the noununk.         |
| n\_-\_c-pl-unk\_le      | Icn, unknown plur                | B won noununks.            |
| n\_-\_c-tt-unk\_le      | Icn, unknown title               | B met noununk C.           |
| aj\_-\_i\_le            | Adj (intersective), no comp      | The big dog won.           |
| aj\_-\_i-att\_le        | Adj, attributive                 | The inner ring is small.   |
| aj\_-\_i-att-nsp\_le    | Adj, attrib, no specifier        | A mere beginner.won.       |
| aj\_-\_i-prd\_le        | Adj, predicative                 | C is awake.                |
| aj\_-\_i-prd-nmd\_le    | Adj, pred, cannot modify         | C is nuts.                 |
| aj\_-\_i-prd-ndpt\_le   | Adj, pred, no mod incl depictve  | The race is over with.     |
| aj\_-\_i-ndpt\_le       | Adj, not depictive               | B swam to the far shore.   |
| aj\_-\_i-wthr\_le       | Adj, weather, expl it subj       | It is cloudy.              |
| aj\_pp\_i-time\_le      | Adj, only 'time', expl it subj   | It is time for the race.   |
| aj\_pp\_i\_le           | Adj, pp comp w/sem empty prep    | B is sure of C.            |
| aj\_pp\_i-prd\_le       | Adj, predicative, pp comp        | B is akin to C.            |
| aj\_pp\_i-obl\_le       | Adj, oblig pp comp               | B is flush with cash.      |
| aj\_pp\_i-ind\_le       | Adj, pp comp w/sem-cont PP       | B is accessible by foot.   |
| aj\_vp\_i-seq\_le       | Adj, vp comp, subj equi          | B is eager to win.         |
| aj\_vp\_i-seq-nmd\_le   | Adj, vp comp, sequi, no modify   | B is supposed to win.      |
| aj\_vp\_i-seq-prp\_le   | Adj, vp comp pr-part, sequi      | B is done running.         |
| aj\_pp-vp\_i-it\_le     | Adj, opt PP, VP comps, it-subj   | It is easy for B to win.   |
| aj\_pp-cp\_i-it\_le     | Adj, opt PP, CP comps, it-subj   | It is possible B won.      |
| aj\_pp-cp\_i-it-c\_le   | Adj, PP, CP w/obl cmpzr, it-sbj  | It is odd that B won.      |
| aj\_pp-vp\_i-tgh\_le    | Adj, PP, VP/NP, it-subj          | The race is tough to win.  |
| aj\_vp\_i-wrth\_le      | Adj, only 'worth'                | The race is worth winning. |
| aj\_np\_gap\_le         | Adj, only 'worth' with gap       | B saw how much it is worth |
| aj\_cp\_i\_le           | Adj, fin/inf CP comp             | B is sure C won.           |
| aj\_cp\_i-fin\_le       | Adj, fin CP comp                 | B is aware C won.          |
| aj\_cp\_i-bse\_le       | Adj, base-form CP comp, it-sbj   | It's imperative that C win |
| aj\_-\_i-wh\_le         | Adj, only 'how'                  | B sees how C feels.        |
| aj\_pp\_i-cmp\_le       | Adj, compar "-er" adj, PP-than   | B is richer than C.        |
| aj\_pp\_i-more\_le      | Adj, only 'more'                 | B has more cats than C.    |
| aj\_pp\_i-onemore\_le   | Adj, only 'one more'             | B has one more cat than C. |
| aj\_pp\_i-cmp-dif\_le   | Adj, only 'different'            | B is different from C.     |
| aj\_pp\_i-cmp-sme\_le   | Adj, only 'same'                 | B has the same cat as C.   |
| aj\_pp\_i-cmp-wthr\_le  | Adj, comparative weather         | B is rainer than C.        |
| aj\_pp\_i-cmp-oth\_le   | Adj, compar, PP comp, not than   | B is closer to C.          |
| aj\_-\_i-sup\_le        | Adj, superlative                 | The fastest runner won.    |
| aj\_-\_i-most\_le       | Adj, only 'most'                 | B has the most cats.       |
| aj\_-\_i-sup-it\_le     | Adj, superl, it-subj             | B is the rainiest place.   |
| aj\_pp\_i-x-to-y\_le    | Adj, only interval 'to'          | B has small to big cats.   |
| aj\_-\_i-mnt-pr\_le     | Adj, named minutes, pre-hd       | It is half past three.     |
| aj\_-\_i-mnt-po\_le     | Adj, named minutes, post-hd      | It is three o'clock.       |
| aj\_-\_i-mnt-app\_le    | Adj, approx minutes, post-hd     | It is three thirtyish.     |
| aj\_-\_i-crd-one\_le    | Adj, card, 1 digit, no cmp       | Eight cats ran.            |
| aj\_-\_i-crd-two\_le    | Adj, card, 2 digit, no cmp       | Thirty cats ran.           |
| aj\_-\_i-crd-thr\_le    | Adj, card, 3 digit, no cmp       | 300 cats ran.              |
| aj\_-\_i-crd-six\_le    | Adj, card, 6 digit, no cmp       | 300,000 cats ran.          |
| aj\_-\_i-crd-nine\_le   | Adj, card, 9 digit, no cmp       | 300,000,000 cats ran.      |
| aj\_-\_i-crd-twlv\_le   | Adj, card, 12 dig, no cmp        | 300,000,000,000 cats ran.  |
| aj\_-\_i-crd-hnd\_le    | Adj, card, only 'hundred'        | Two hundred cats ran.      |
| aj\_-\_i-crd-dzn\_le    | Adj, card, only 'dozen'          | Two dozen cats ran.        |
| aj\_-\_i-crd-thd\_le    | Adj, card, only 'thousand'       | Two thousand cats ran.     |
| aj\_-\_i-crd-mln\_le    | Adj, card, only 'million'        | Two million cats ran.      |
| aj\_-\_i-crd-bln\_le    | Adj, card, only 'billion'        | Two billion cats ran.      |
| aj\_-\_i-crd-trln\_le   | Adj, card, only 'trillion'       | Two trillion cats ran.     |
| aj\_-\_i-card-app\_le   | Adj, card, approx, 2 dig         | B has thirtyish cats.      |
| aj\_np\_i-crd-one\_le   | Adj, card, 1 dig, comp           | Two and a half teams ran.  |
| aj\_np\_i-crd-nsp\_le   | Adj, crd, 2 dg, comp,no sp       | Thirty-two cats ran.       |
| aj\_np\_i-crd-hnd\_le   | Adj, card, only 'hundred'        | Two hundred ten cats ran.  |
| aj\_np\_i-crd-thd\_le   | Adj, card, only 'thousnd'        | Two thousand ten cats ran. |
| aj\_np\_i-crd-mln\_le   | Adj, card, only 'million'        | Two million ten cats ran.  |
| aj\_np\_i-crd-bln\_le   | Adj, card, only 'billion'        | Two billion ten cats ran.  |
| aj\_np\_i-crd-trln\_le  | Adj, card, only 'trilln'         | Two trillion ten cats ran. |
| aj\_-\_i-ord-one\_le    | Adj, ord, 1 digit, no comp       | The ninth cat won.         |
| aj\_-\_i-ord-two\_le    | Adj, ord, 2 digit, no comp       | The thirtieth cat won.     |
| aj\_-\_i-ord-thr\_le    | Adj, ord, 3 digit, no comp       | The 300th cat won.         |
| aj\_-\_i-ord-six\_le    | Adj, ord, 6 digit, no comp       | The 300,000th cat won.     |
| aj\_-\_i-ord-nine\_le   | Adj, ord, 9 digit, no comp       | The 300,000,000th cat won. |
| aj\_-\_i-ord-twlv\_le   | Adj, ord, 12 dig, no comp        | A 300,000,000,000th cat is |
| aj\_-\_i-ord-hnd\_le    | Adj, ord, only 'hundredth'       | The hundredth cat won.     |
| aj\_-\_i-ord-thd\_le    | Adj, ord, only 'thousandth'      | The thousandth cat won.    |
| aj\_-\_i-ord-mln\_le    | Adj, ord, only 'millionth'       | The millionth cat won.     |
| aj\_-\_i-one\_le        | Adj, card, only 'one', mod       | One cat ran.               |
| aj\_np\_i-frct-one\_le  | First half of fraction w/'one'   | Two and one third eggs are |
| aj\_np\_i-frct-a\_le    | First half of fraction w/'a'     | Two and a third eggs are.  |
| aj\_np\_i-frct-an\_le   | First half of fraction w/'an'    | Two and an eighth eggs are |
| aj\_np\_i-frct-ath\_le  | Fraction with 'another'          | Two and another third are. |
| aj\_np\_i-frct\_le      | Full fraction                    | Two and a half eggs are.   |
| aj\_-\_i-one-nmd\_le    | Adj, only 'one' cannot modify    | The cat weighs a kilo.     |
| aj\_-\_i-an-nmd\_le     | Adj, only card 'an', no modif    | The cat weighs an ounce.   |
| aj\_-\_i-num\_le        | Adj, only 'several/a few'        | Cats weigh several kilos.  |
| aj\_-\_i-nsp\_le        | Adj, mod nouns w/explicit spr    | The last dog won.          |
| aj\_-\_i-nsp-att\_le    | Adj, attrib, mod n w/expl spr    | That very dog won.         |
| aj\_-\_i-many\_le       | Adj, only 'many'                 | Many dogs ran.             |
| aj\_-\_i-much\_le       | Adj, only 'much'                 | B didn't win much money.   |
| aj\_-\_i-mneg\_le       | Adj, only 'not many/not much'    | Not many dogs ran.         |
| aj\_-\_i-cmpd\_le       | Adj, human poss cmpnd            | The doctor's office called |
| aj\_-\_prt\_le          | Adj particle, sem. empty         | B tore open the letter.    |
| aj\_-\_i-poss\_le       | Adj, only 'own'                  | B's own dog won.           |
| aj\_np\_i\_le           | Adj, NP comp                     | B isn't worth the effort.  |
| aj\_-\_i-unk\_le        | Adj, unknown positive            | The adjunk dog ran.        |
| aj\_-\_i-cmp-unk\_le    | Adj, unknown comparative         | The compadjunk dog ran.    |
| aj\_-\_i-sup-unk\_le    | Adj, unknown superlative         | The supadjunk dog ran.     |
| av\_-\_s-vp\_le         | Scopal, VP                       | B possibly won.            |
| av\_-\_s-vp-po\_le      | Scop, VP, post-hd                | B won too.                 |
| av\_-\_s-vp-pr\_le      | Scop, VP, pre-hd                 | B thereby won.             |
| av\_-\_s-vp-x\_le       | Scop, VP w/aux head              | B is supposedly C.         |
| av\_-\_s-cp\_le         | Scop, S                          | Actually B won.            |
| av\_-\_s-cp-pr\_le      | Scop, S, pre-hd                  | Obviously B won.           |
| av\_-\_s-cpp-pr\_le     | Scop, S-prop, pre-hd             | Evidently B won.           |
| av\_-\_s-cp-nsp-po\_le  | Scop, S, no spec, post-hd        | B won for sure.            |
| av\_-\_s-cp-nsp-pr\_le  | Scop, S, no spec, pre-hd         | Hence B won.               |
| av\_-\_s-cp-mc-pr\_le   | Scop, S main cls (mc), pre-hd    | No, B won.                 |
| av\_-\_s-not\_le        | Scop, VP, just 'not'             | B did not win.             |
| av\_-\_s-not-prdp\_le   | Scop, 'not', modify PrdP         | Anyone not happy loses.    |
| av\_-\_s-negmod\_le     | Scop, modify 'not': 'probably'   | B is probably not C.       |
| av\_-\_s-rather\_le     | Scop, just 'rather'              | B would rather not win.    |
| av\_-\_i-vp\_le         | Intersective, VP                 | B quickly won.             |
| av\_-\_i-vp-po\_le      | Int, VP post-hd                  | B ran fast.                |
| av\_-\_i-vp-pr\_le      | Int, VP pre-hd                   | B nearly won.              |
| av\_-\_i-ap-pp\_le      | Int, AP or PP                    | Anyone currently ahead won |
| av\_-\_i-vp-x\_le       | Int, VP w/aux head               | B can indeed win.          |
| av\_-\_i-vp-x-nmd\_le   | Int, only complement of aux      | B can in any case win.     |
| av\_-\_i-vp-x-now\_le   | Int, just 'now'                  | B can now win.             |
| av\_-\_i-vp-po-nmb\_le  | Int, VP post-hd, not extracted   | B can't win either.        |
| av\_-\_dc-pr\_le        | Disc adv, pre-hd                 | Folks, B won.              |
| av\_-\_dc-po\_le        | Disc, post-hd                    | B won, folks.              |
| av\_-\_dc-grt-pr\_le    | Disc, greeting, pre-hd           | Hello, B is here.          |
| av\_-\_dc-grt-po\_le    | Disc, greeting, post-hd          | We're leaving, bye.        |
| av\_-\_dc-like-pr\_le   | Disc, 'like'-type, pre-hd        | B found like the best cat. |
| av\_-\_dc-like-po\_le   | Disc, 'like'-type, post-hd       | B sent C, I think, to D.   |
| av\_-\_dc-pls\_le       | Disc, just 'please'              | Please leave.              |
| av\_-\_dg\_le           | Degree spec (deg)                | B is incredibly rich.      |
| av\_-\_dg-v\_le         | Deg, very-type                   | B is very rich.            |
| av\_-\_dg-m\_le         | Deg, much-type                   | B is much richer.          |
| av\_-\_dg-jov\_le       | Deg, just-only-very              | B won just the first race. |
| av\_-\_dg-jo\_le        | Deg, just-only                   | B won only the first race. |
| av\_-\_dg-tt\_le        | Deg, this-that                   | B isn't that rich.         |
| av\_-\_dg-dir\_le       | Deg, 'due north'                 | B ran due north.           |
| av\_-\_dg-jov-only\_le  | Deg, just just-only-very         | B ran straight up the hill |
| av\_-\_dg-det\_le       | Deg, modify det                  | Not every runner won.      |
| av\_-\_dg-ppdir\_le     | Deg, modify dir PP               | B sank well into the sand. |
| av\_-\_dg-ap\_le        | Deg, modify AP                   | The race is wide open.     |
| av\_-\_dg-any\_le       | Deg, just 'any'                  | B isn't any richer.        |
| av\_-\_dg-v-wh\_le      | Deg, WH very-type                | B saw how rich C is.       |
| av\_-\_dg-m-wh\_le      | Deg, WH much-type                | B saw how much richer C is |
| av\_pp\_dg-as\_le       | Deg, just 'as', PP-as comp       | B is as rich as C.         |
| av\_vp\_dg-too\_le      | Deg, just 'too', inf VP-CP comp  | B is too poor to win.      |
| av\_vpslnp\_dg-too\_le  | Deg, 'too' with VP/NP comp       | B is too big to hide.      |
| av\_cp\_dg-so\_le       | Deg, just 'so', CP comp          | B is so fast that he won.  |
| av\_pp\_dg-cmp\_le      | Deg, just 'more/less', PP comp   | B is less rich than C.     |
| av\_-\_dg-cmp-so\_le    | Deg, 'so/as/too' no comp         | B is so fast.              |
| av\_-\_dg-cmp-more\_le  | Deg, 'more/less' no comp         | B is less rich.            |
| av\_-\_dg-enough\_le    | Deg, just 'enough'               | B is rich enough.          |
| av\_-\_dg-sup\_le       | Deg, superl                      | The most famous dog won.   |
| av\_-\_dg-supdeg\_le    | Deg, spec of superl              | The next fastest dog won.  |
| av\_-\_pr-myself\_le    | Refl pro modifier of VP          | I did it myself.           |
| av\_-\_pr-yrself\_le    | Refl pro modifier of VP          | You did it yourself.       |
| av\_-\_pr-herself\_le   | Refl pro modifier of VP          | She did it herself.        |
| av\_-\_pr-himself\_le   | Refl pro modifier of VP          | He did it himself.         |
| av\_-\_pr-itself\_le    | Refl pro modifier of VP          | It did it itself.          |
| av\_-\_pr-oneself\_le   | Refl pro modifier of VP          | One did it oneself.        |
| av\_-\_pr-ourslvs\_le   | Refl pro modifier of VP          | We did it ourselves.       |
| av\_-\_pr-yrslvs\_le    | Refl pro modifier of VP          | You did it yourselves.     |
| av\_-\_pr-thmslvs\_le   | Refl pro modifier of VP          | They did it themselves.    |
| av\_-\_i-unk\_le        | Adv, int, unknown                | C arrived advunk.          |
| p\_np\_i-nger\_le       | Prep, np, no gerund              | B was hired as a writer.   |
| p\_np\_i-nm\_le         | Prep, np, noun mod               | B knew a lot about C.      |
| p\_np\_i-than\_le       | Prep, np, 'than' FIX (eliminate) | B has more to say than C.  |
| p\_np\_i-nm-no-tm\_le   | Prep, np, non-temp noun mod      | B went into the house.     |
| p\_np\_i-nm-poss\_le    | Prep, np, poss 'of'              | The cities of France grew. |
| p\_np\_i-poss-gen\_le   | Prep, np, genitive NP            | Those dogs of B's barked.  |
| p\_np\_i-ngap\_le       | Prep, np, no gap                 | B has grown since 1990.    |
| p\_np\_ptcl\_le         | Prep, np, sem empty              | B relies on C.             |
| p\_np\_ptcl-ngap\_le    | Prep, np, sem empty, no gap      | B is taller than C.        |
| p\_np\_ptcl-of\_le      | Prep, np, sem empty, meas-np ok  | B reached a height of 3 ft |
| p\_np\_i\_le            | Prep, np, intersective           | B sang for C.              |
| p\_np\_i-reg\_le        | Prep, np, non-temp               | B stood behind C.          |
| p\_np\_i-dgsp\_le       | Prep, np, no meas-np specifier   | B stood right by C.        |
| p\_np\_i-ger\_le        | Prep, np, gerund                 | B won by singing well.     |
| p\_np\_i-nsp-ngap\_le   | Prep, np, no gap, no specifier   | B won nothing but the gold |
| p\_np\_i-tmp\_le        | Prep, np, temporal               | The game on Monday is here |
| p\_np\_i-tmp-vm\_le     | Prep, np, temporal, vp mod       | B had won by Friday.       |
| p\_pp\_i-coprd\_le      | Prep, pp                         | B wins except on clay.     |
| p\_np-ptcl\_i\_le       | Prep, np, prtcl, only 'from'     | B won from Monday on.      |
| p\_np-pp\_i-frm-to\_le  | Prep, np, pp, only 'from'        | B won from April to July.  |
| p\_nb-pp\_i-frm-to\_le  | Prep, nbar, pp, only 'from'      | B ran from room to room.   |
| p\_vp\_i\_le            | Prep, vp(prd), only 'as'         | The price was as expected. |
| p\_prd\_ptcl\_le        | Prep, prdp, sem empty            | B strikes C as clever.     |
| p\_prd\_ptcl-ngap\_le   | Prep, prdp, no gap               | B is older than C.         |
| p\_prd\_i\_le           | Prep, prdp, n mod, only 'when'   | Kids when hungry complain. |
| p\_np\_i-nnm\_le        | Prep, NP, no noun mod            | B ran up the hill.         |
| p\_np\_i-nnm-npro\_le   | Prep, NP, nonpro, no noun mod    | B waited until the end.    |
| pp\_-\_i\_le            | PP, intersective                 | B saw C above.             |
| pp\_-\_i-vm\_le         | PP, vp mod                       | B left right away.         |
| pp\_-\_i-nm\_le         | PP, noun mod                     | We took two books each.    |
| pp\_-\_i-dir\_le        | PP, directional                  | B flew across.             |
| pp\_-\_i-dir-nnm\_le    | PP, directional, no noun mod     | B flew by.                 |
| pp\_-\_i-nm-tmp\_le     | PP, temporal noun mod            | B arrived the day after.   |
| pp\_-\_i-po\_le         | PP, postposition (ARG2 as spec)  | B arrived two days ago.    |
| pp\_-\_i-nnm\_le        | PP, no noun mod                  | B ran on.                  |
| pp\_-\_ptcl\_le         | PP, sem empty                    | B looked forward to it.    |
| p\_nb\_i\_le            | Prep, nbar, nontemp noun         | B arrived by car.          |
| p\_nb\_i-per\_le        | Prep, nbar, temp noun ok         | One cat per dog is good.   |
| p\_nb\_i-oblspr\_le     | Prep, nbar, oblig nbar spec      | B approached step by step. |
| p\_nb\_i-nm\_le         | Prep, nbar, noun mod, con onset  | B read ten pages a day.    |
| p\_nb\_i-nm-an\_le      | Prep, nbar, noun mod, voc onset  | B read ten pages an hour.  |
| p\_nb\_i-nmd\_le        | Prep, nbar, no mod               | That kind of dog barks.    |
| p\_np\_i-msr\_le        | Prep, NP, measure phr            | B slept every afternoon.   |
| pp\_-\_i-wh\_le         | PP, WH                           | B knew why C won.          |
| pp\_-\_i-rel\_le        | PP, relative                     | B knew times when C won.   |
| p\_ap\_i\_le            | Prep, adj, only 'as'             | B did as early as possible |
| p\_np\_i-prd-a\_le      | Prep, NP, prednom, con onset     | It is a pleasure to win.   |
| p\_np\_i-prd-an\_le     | Prep, NP, prednom, voc onset     | It is an honor to be here. |
| p\_cp\_s\_le            | Prep, S, subord                  | B won since C lost.        |
| p\_cp\_s-ncop\_le       | Prep, S, nocop frag              | With B losing, C can win.  |
| p\_cp\_s-if-unsp\_le    | Prep, S, subord, only 'if'       | B wins if C loses.         |
| p\_vp\_inf\_le          | Prep, VP, inf                    | B raced in order to win.   |
| p\_prd\_s\_le           | Prep, pred-phr, scopal           | B sulked while unhappy.    |
| p\_prd\_s-v-p\_le       | Prep, pred-phr, non-adjective    | B won while in Paris.      |
| p\_np\_s\_le            | Prep, NP, subord                 | Of these dogs, none won.   |
| p\_adv\_s\_le           | Prep, disc-adv, subord           | B won, so yes.             |
| d\_-\_pl\_le            | Det, plural                      | These dogs barked.         |
| d\_-\_pl-modn\_le       | Det, plural, noun obl mod - FIX  | Another six dogs barked.   |
| d\_-\_sgm\_le           | Det, sing, deictic               | This dog barked.           |
| d\_-\_next\_le          | Det, only 'next'                 | B arrives next week.       |
| d\_-\_last\_le          | Det, only 'last'                 | B arrived last week.       |
| d\_-\_proxday\_le       | Det, proximal day                | B arrives tomorrow morning |
| d\_-\_all-tm\_le        | Det, with time noun, only 'all'  | B slept all afternoon.     |
| d\_-\_prt\_le           | Det, partitive okay              | Either dog will bark.      |
| d\_-\_prt-div\_le       | Det, partv, divisible            | Some rice arrived.         |
| d\_-\_prt-anthr\_le     | Det, partv, only 'another'       | Another dog arrived.       |
| d\_-\_prt-sg\_le        | Det, partv, singular             | Each dog barked.           |
| d\_-\_prt-sgm-nag\_le   | Det, partv, sing-mass, no agrmt  | Little rice arrived.       |
| d\_-\_prt-pl\_le        | Det, partv, plural               | Several dogs barked.       |
| d\_-\_prt-pl-both\_le   | Det, partv, plural, only 'both'  | Both dogs barked.          |
| d\_-\_prt-plm\_le       | Det, partv, plural-mass          | B has enough rice.         |
| d\_-\_prt-plm-unsp\_le  | Det, partv, pl-mass, unsp agr    | B never has such rice.     |
| d\_-\_prt-plm-nag\_le   | Det, partv, pl-mass, no agr      | B has less rice.           |
| d\_-\_prt-unsp\_le      | Det, partv, only 'which'         | B saw which rice grew.     |
| d\_-\_no\_le            | Det, only 'no'                   | No book arrived.           |
| d\_-\_ndiv\_le          | Det, only individ 'some'         | Some book arrived.         |
| d\_-\_the\_le           | Det, only 'the'                  | The book arrived.          |
| d\_-\_wh\_le            | Det, nnly 'what'                 | B knew what book he had.   |
| d\_-\_sg-nmd\_le        | Det, sing, not modif, con onset  | A book arrived.            |
| d\_-\_sg-nmd-an\_le     | Det, sing, not modif, voc onset  | An apple arrived.          |
| d\_-\_sg-every\_le      | Det, sing, only 'every'          | Every dog barked.          |
| d\_-\_wh-poss\_le       | Det, only 'whose'                | B knew whose dog barked.   |
| d\_-\_poss-her\_le      | Det, only 'her'                  | Her dog barked.            |
| d\_-\_poss-his\_le      | Det, only 'his'                  | His dog barked.            |
| d\_-\_poss-his-her\_le  | Det, only 'his/her'              | His/her dog barked.        |
| d\_-\_poss-its\_le      | Det, only 'its'                  | Its tail wagged.           |
| d\_-\_poss-my\_le       | Det, only 'my'                   | My dog barked.             |
| d\_-\_poss-our\_le      | Det, only 'our'                  | Our dog barked.            |
| d\_-\_poss-their\_le    | Det, only 'their'                | Their dog barked.          |
| d\_-\_poss-your\_le     | Det, only 'your'                 | Your dog barked.           |
| d\_-\_poss-rel\_le      | Det, only relative 'whose'       | Men whose dogs bark laugh. |
| d\_-\_poss-mine\_le     | Det, only 'mine'                 | Mine barked.               |
| d\_-\_poss-ours\_le     | Det, only 'ours'                 | Ours barked.               |
| d\_-\_poss-yours\_le    | Det, only 'yours'                | Yours barked.              |
| d\_-\_poss-his-ns\_le   | Det, only 'his'                  | His barked.                |
| d\_-\_poss-hers\_le     | Det, only 'hers'                 | Hers barked.               |
| d\_-\_poss-theirs\_le   | Det, only 'theirs                | Theirs barked.             |
| d\_-\_freerel\_le       | Det, free relative               | Whichever dog barks wins.  |
| d\_-\_month\_le         | Det, month plus 'the'            | October the tenth arrived. |
| c\_xp\_and\_le          | Conj, only 'and'                 | B and C arrived.           |
| c\_xp\_and-both\_le     | Conj, 'and' with 'both'          | Both B and C arrived.      |
| c\_xp\_and-then\_le     | Conj, only 'and then'            | B saw C and then D.        |
| c\_xp\_and-then-fr\_le  | Conj, 'and then' with 'first'    | B saw first C and then D.  |
| c\_xp\_and-also\_le     | Conj, only 'and also'            | B saw C and also D.        |
| c\_xp\_and-yet\_le      | Conj, only 'and yet'             | B ran fast and yet lost.   |
| c\_xp\_then\_le         | Conj, only 'then'                | B tripped then fell.       |
| c\_xp\_then-first\_le   | Conj, 'then' with 'first'        | B first tripped then fell. |
| c\_xp\_and-so\_le       | Conj, only 'and so'              | B tripped asn so fell.     |
| c\_xp\_and-finally\_le  | Conj, only 'and finally'         | B raced and finally won.   |
| c\_xp\_or-else\_le      | Conj, only 'or else'             | B won or else tied.        |
| c\_xp\_except-that\_le  | Conj, only 'except that'         | B'd win except that C did. |
| c\_xp\_except\_le       | Conj, only 'except'              | B would win except C did.  |
| c\_xp\_aswellas\_le     | Conj, only 'as well as'          | B saw C as well as D.      |
| c\_xp\_aswellas-bt\_le  | Conj, 'as well as' with 'both'   | B saw both C as well as D. |
| c\_xp\_but\_le          | Conj, only 'but'                 | B ran fast but lost.       |
| c\_xp\_nor\_le          | Conj, only 'nor'                 | B can't sing nor dance.    |
| c\_xp\_nor-neither\_le  | Conj, 'nor' with 'neither'       | B neither sang nor danced. |
| c\_xp\_or\_le           | Conj, only 'or'                  | B saw C or D.              |
| c\_xp\_or-either\_le    | Conj, 'or' with 'either'         | B saw either C or D.       |
| c\_xp\_plus\_le         | Conj, only 'plus'                | B saw C plus D.            |
| c\_xp\_plus-minus\_le   | Conj, only '+/-'                 | B saw them +/- C.          |
| c\_xp\_so\_le           | Conj, only 'so'                  | B runs fast so should win. |
| c\_xp\_vs\_le           | Conj, only 'vs'                  | B prefers C vs. D.         |
| c\_xp\_minus\_le        | Conj, only 'minus'               | B saw everyone minus C.    |
| c\_xp\_but-not\_le      | Conj, only 'but not'             | B saw C but not D.         |
| c\_xp\_but-then\_le     | Conj, only 'but then'            | B ran fast but then lost.  |
| c\_xp\_nottomentn\_le   | Conj, only 'not to mention'      | B saw C not to mention D.  |
| c\_xp\_amp\_le          | Conj, only ampersand             | B saw C & D.               |
| c\_xp\_amp-both\_le     | Conj, ampersand with 'both'      | B saw both C & D.          |
| c\_xp\_rather\_le       | Conj, only 'rather than'         | B saw C rather than D.     |
| c\_xp\_instead\_le      | Conj, only 'instead of'          | B saw C instead of D.      |
| c\_xp\_and-or\_le       | Conj, only 'and/or'              | B saw C and/or D.          |
| c\_xp\_not\_le          | Conj, only 'not'                 | B saw C not D.             |
| c\_xp\_yet\_le          | Conj, only 'yet'                 | B ran fast yet lost.       |
| c\_xp\_even\_le         | Conj, only 'even'                | B saw everyone even C.     |
| c\_xp\_after\_le        | Conj, only 'after'               | Dog after dog barked.      |
| c\_xp\_both-mrk\_le     | Conj, 'both' paired with 'and'   | B saw both C and D.        |
| c\_xp\_either-mrk\_le   | Conj, 'either' paired with 'or'  | B saw either C or D.       |
| c\_xp\_neither-mrk\_le  | Conj, 'neither' prd with 'nor'   | B saw neither C nor D.     |
| c\_xp\_first-mrk\_le    | Conj, 'first' prd w/ 'and then'  | B saw first C and then D.  |
| c\_xp\_and-num\_le      | Conj, in complex number exprs    | Two hundred and ten won.   |
| c\_xp\_and-fract\_le    | Conj, in fractions               | Two and a half teams won.  |
| c\_-\_etc\_le           | Conj, only 'etc.'                | B saw C, D, etc.           |
| c\_-\_etc-qmark\_le     | Conj, only 'etc?'                | Did B see C, D, etc?       |
| c\_-\_except\_le        | Conj, only 'except'              | B couldn't win except ...  |
| c\_-\_except-coln\_le   | Conj, only 'except:'             | B brought nothing except:  |
| cm\_np-vp\_that\_le     | Cmplzr, only 'that'              | B knew that we won.        |
| cm\_np-vp\_that-sv\_le  | Cmplzr, only subjunctive 'that'  | B insists that C be here.  |
| cm\_np-vp\_for\_le      | Cmplzr, only 'for'               | B hopes for C to win.      |
| cm\_np-vp\_like\_le     | Cmplzr, 'like'                   | He looks like he'll win.   |
| cm\_vp\_to\_le          | Cmplzr, 'to'                     | B tried to win.            |
| cm\_vp\_to-nprop\_le    | Cmplzr, 'to', no msg (raising)   | B seems to win.            |
| cm\_vp\_and\_le         | Cmplzr, 'and'                    | B will try and win.        |
| cm\_vp\_but\_le         | Cmplzr, 'but'                    | B can't help but win.      |
| cm\_vp\_from\_le        | Cmplzr, 'from'                   | B prevents C from winning. |
| cm\_-\_to\_le           | Cmplzr, 'to' elided              | B tried to.                |
| cm\_-\_to-nprop\_le     | Cmplzr, 'to' no msg, elided      | B seemed to.               |
| cm\_np-vp\_wh\_le       | Cmplzr, 'whether'                | B wondered whether C won.  |
| cm\_np-vp\_if-indc\_le  | Cmplzr, 'if'                     | B wondered if C won.       |
| cm\_np-vp\_if-sv\_le    | Cmplzr, 'if' subjunctive         | B'd know if C were here.   |
| cm\_np-vp\_how\_le      | Cmplzr, 'how come'               | B wondered how come C won. |
| cm\_vp\_wh\_le          | Cmplzr, 'whether' with VP        | B wondered whether to run. |
| x\_-\_so-cp\_le         | Pro-form CP, only 'so'           | B thought so.              |
| x\_-\_why-cp\_le        | Pro-form CP, only 'why, how'     | B knew how.                |
| x\_xp\_howabt-n-p\_le   | WH-about, NP or PP comp          | How about rice?            |
| x\_pp\_howabt\_le       | WH-about, only 'how long'        | How long before C arrives? |
| x\_cp\_howabt\_le       | WH-about, CP comp                | How about we leave now?    |
| x\_vp\_howabt\_le       | WH-about, VP comp                | How about leaving now?     |
| x\_vp\_why\_le          | WH-about, only 'why', VP comp    | Why leave now?             |
| x\_-\_why\_le           | WH-about, no comp                | Why not?                   |
| x\_-\_wh-the-hell\_le   | Emph, comp of WH-words           | Who the hell told you?     |
| x\_-\_am-pm\_le         | Time expr, only 'am/pm'          | B arrived at ten pm.       |
| x\_-\_bc-ad\_le         | Time expr, only 'bc/ad'          | It was built in 500 A.D.   |
| pt\_-\_s-dash\_le       | Punct, sentence dash             | B arrived - C left.        |
| pt\_-\_3dots-rgt\_le    | Punct, three dots S-final        | B arrived ...              |
| pt\_-\_3dots-lft\_le    | Punct, three dots S-initial      | ... C left.                |
| pt\_-\_dbl-hyphn\_le    | Punct, double hyphen             | B arrived -- C left.       |
| pt\_-\_hyphn-rgt\_le    | Punct, single hyphen             | B - the winner - arrived.  |
|                         |                                  |                            |

------------------------------------------------------------------------

\|\|

------------------------------------------------------------------------

\|\|

------------------------------------------------------------------------

\|\|
