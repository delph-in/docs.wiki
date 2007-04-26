This page contains some notes on the lexical types used in Jacy.

There is also an
[http://pc1.ku-ntt-unet.ocn.ne.jp/\~hashimoto/lextypedb/ on-line
database](http://pc1.ku-ntt-unet.ocn.ne.jp/~hashimoto/lextypedb/%20on-line%20database).
The password protection will be removed as soon as we can.

## Postpositions

Postpositions connect two objects in the grammar.

Case postpositions (such as が, を, に) do not add their own elementary
predicate, but serve to constrain which argument of the predicate they
modify is filled by their complement.

Other postpostions are two place predicates, where the thing they modify
(typically appearing on the right) is the external argument (ARG1) and
their complement is the ARG2: ARG2のARG1, ARG1はARG2.

Predicates with preposition type semantics are introduced by some rules:

-   relative-clause-rule which introduces topic\_p\_rel with the verb as
    ARG1 and the noun as ARG2.

-   wh-adv-sem-type which introduces unspec\_p\_manner\_rel

-   adv\_np\_rule-type which introduces unspec\_p\_rel, changing date
    nouns into pps.
