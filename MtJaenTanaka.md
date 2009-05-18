# Tanaka Corpus Development Data

|                                                       |          |                              |                              |                         |                             |           |           |           |
|-------------------------------------------------------|----------|------------------------------|------------------------------|-------------------------|-----------------------------|-----------|-----------|-----------|
| Changes                                               | Date     | Parse Coverage               | Transfer Coverage            | Generation Coverage     | End-to-End Coverage         | NEVA      | Oracle    | F1        |
| -0902DICT, +0TGT                                      | 09/05/18 |                              |                              |                         |                             |           |           |           |
| -TERG, -TERGDICT, +0902, +0902DICT                    | 09/05/18 | **3721** / 4500 (**82.69%**) | 1631 / 3721 (43.83%)         | 721 / 1631 (44.21%)     | 721 / 4500 (16.02%)         | **16.56** | 21.56     | 16.29     |
| +TERG, +TERGDICT                                      | 09/05/16 | **3721** / 4500 (**82.69%**) | 1565 / 3721 (42.06%)         | 624 / 1565 (39.87%)     | 624 / 4500 (13.87%)         | 15.62     | 21.62     | 14.69     |
| +SVN                                                  | 09/05/14 | **3721** / 4500 (**82.69%**) | 1600 / 3721 (43.00%)         | 723 / 1600 (45.19%)     | 723 / 4500 (16.07%)         | 16.26     | 22.63     | 16.16     |
| +RELATIONAL\_N2, +TAME, +NAKEREBA, +MOSES, +CVS\_HEAD | 11/11    | 3599 / 4500 (79.98%)         | **1711** / 3599 (**47.54%**) | **937** / 1711 (54.76%) | **937** / 4500 (**20.82%**) | 14.67     | 20.67     | **17.21** |
| +T5000, +BOOT                                         | 11/08    | 3541 / 4409 (80.31%)         | 1667 / 3541 (47.08%)         | 903 / 1667 (54.17%)     | 903 / 4409 (20.48%)         | 14.32     | 23.00     | 16.86     |
| +UNKNOWN                                              | 11/04    | 3606 / 4499 (80.15%)         | 1492 / 3606 (41.38%)         | 852 / 1492 (57.10%)     | 852 / 4499 (18.94%)         | 14.33     | 23.64     | 16.31     |
| +LMC, +SEMI, -GIZA                                    | 11/02    | 3607 / 4500 (80.16%)         | 1351 / 3607 (37.45%)         | 801 / 1351 (59.29%)     | 801 / 4500 (17.80%)         | 14.33     | 23.65     | 15.88     |
| -LMD                                                  | 11/01    | 3606 / 4499 (80.15%)         | 988 / 3606 (27.40%)          | 681 / 988 (68.93%)      | 681 / 4499 (15.14%)         | 13.02     | **24.64** | 14.00     |
| -LMC, +GIZA, +LMD                                     | 10/31    | 3607 / 4500 (80.16%)         | 989 / 3607 (27.42%)          | 682 / 989 (68.96%)      | 682 / 4500 (15.16%)         | 14.37     | **24.64** | 14.75     |
| -T10000, +CVS, +LMC                                   | 10/30    | 3606 / 4499 (80.15%)         | 988 / 3606 (27.40%)          | 682 / 988 (69.03%)      | 682 / 4499 (15.16%)         | 14.69     | **24.64** | 14.92     |
| +T10000                                               | 10/26    | 3605 / 4499 (80.13%)         | 1095 / 3605 (30.37%)         | 724 / 1095 (66.12%)     | 724 / 4499 (16.09%)         | 13.67     | 24.29     | 14.78     |
| +NO\_AMBIGUOUS\_V3, +RELATIONAL\_N                    | 10/24    | 3607 / 4500 (80.16%)         | 1010 / 3607 (28.00%)         | 692 / 1010 (68.51%)     | 692 / 4500 (15.38%)         | 13.66     | **24.64** | 14.47     |
| +GEN2, +GEDICT2, + NO\_AMBIGUOUS\_V2                  | 10/21    | 3625 / 4500 (80.56%)         | 872 / 3625 (24.06%)          | 605 / 872 (69.38%)      | 605 / 4500 (13.44%)         | 13.67     | 23.63     | 13.56     |
| +NEW\_TANAKA                                          | 10/20    | 3484 / 4500 (77.42%)         | 882 / 3484 (25.32%)          | 618 / 882 (70.07%)      | 618 / 4500 (13.73%)         | 13.66     | 23.64     | 13.70     |
| -UNKNOWN, +PN, +NO\_AMBIGUOUS\_V                      | 10/13    | 3550 / 4500 (78.89%)         | 911 / 3550 (25.66%)          | 636 / 911 (69.81%)      | 636 / 4500 (14.13%)         | 13.67     | 23.63     | 13.90     |
| +UNKNOWN, -IN\_DOMAIN                                 | 10/11    | 3564 / 4499 (79.22%)         | 1288 / 3564 (36.14%)         | 822 / 1288 (63.82%)     | 822 / 4499 (18.27%)         | 12.36     | 21.66     | 14.75     |
| +DISCOURSE, CORRECT\_GRAMMAR                          | 09/28    | 3566 / 4500 (79.24%)         | 972 / 3566 (27.26%)          | 651 / 972 (66.98%)      | 651 / 4500 (14.47%)         | 12.67     | 21.97     | 13.51     |
| +DISCOURSE                                            | 09/25    | 3567 / 4500 (79.27%)         | 967 / 3567 (27.11%)          | 647 / 967 (66.91%)      | 647 / 4500 (14.38%)         | 12.67     | 22.32     | 13.47     |
| +IN\_DOMAIN                                           | 07/22    | 3551 / 4500 (78.91%)         | 861 / 3551 (24.25%)          | 617 / 861 (71.66%)      | 617 / 4500 (13.71%)         | 13.65     | 23.28     | 13.68     |
| +WA                                                   | 06/26    | 3551 / 4500 (78.91%)         | 866 / 3551 (24.39%)          | 625 / 866 (72.17%)      | 625 / 4500 (13.89%)         | 13.65     | 22.94     | 13.77     |
| +VN3                                                  | 06/19    | 3543 / 4500 (78.73%)         | 861 / 3543 (24.30%)          | 610 / 861 (70.85%)      | 610 / 4500 (13.56%)         | 13.00     | 22.97     | 13.27     |
| -STRICT\_N, -STRICT\_V, -VN, +VN2                     | 06/18    | 3543 / 4500 (78.73%)         | 857 / 3543 (24.19%)          | 598 / 857 (69.78%)      | 598 / 4500 (13.29%)         | 12.69     | 22.66     | 12.98     |
| +PET, +PMODEL                                         | 06/17    | 3543 / 4500 (78.73%)         | 882 / 3543 (24.89%)          | 612 / 882 (69.39%)      | 612 / 4500 (13.60%)         | 12.69     | 22.66     | 13.13     |
| -NO\_SPURIOUS                                         | 06/16    | 3013 / 4499 (66.97%)         | 730 / 3013 (24.23%)          | 528 / 730 (**72.33%**)  | 528 / 4499 (11.74%)         | 12.68     | 22.32     | 12.19     |
| -CONJ                                                 | 06/16    | 3068 / 4500 (68.18%)         | 742 / 3068 (24.19%)          | 510 / 742 (68.73%)      | 510 / 4500 (11.33%)         | 14.04     | 22.64     | 12.54     |
| +NO\_SPURIOUS, +CONJ                                  | 06/15    | 3068 / 4500 (68.18%)         | 777 / 3068 (25.33%)          | 528 / 777 (67.95%)      | 528 / 4500 (11.73%)         | 13.36     | 22.32     | 12.49     |
| +GEDICT                                               | 06/15    | 3014 / 4500 (66.98%)         | 722 / 3014 (23.95%)          | 520 / 722 (72.02%)      | 520 / 4500 (11.56%)         | 13.37     | 22.31     | 12.40     |
| +VN, +STRICT\_N, +STRICT\_V                           | 06/14    | 3014 / 4500 (66.98%)         | 703 / 3014 (23.32%)          | 500 / 703 (71.12%)      | 500 / 4500 (11.11%)         | 13.69     | 22.64     | 12.27     |
| +GEN                                                  | 06/14    | 3014 / 4500 (66.98%)         | 691 / 3014 (22.93%)          | 491 / 691 (71.06%)      | 491 / 4500 (10.91%)         | 14.04     | 23.00     | 12.28     |
| +IF/THEN                                              | 06/09    | 2779 / 4500 (61.76%)         | 679 / 2779 (24.43%)          | 487 / 679 (71.72%)      | 487 / 4500 (10.82%)         | 14.70     | 23.35     | 12.47     |
| +HAND, +SYNC                                          | 06/07    | 2779 / 4500 (61.76%)         | 662 / 2779 (23.82%)          | 478 / 662 (72.21%)      | 478 / 4500 (10.62%)         | 14.36     | 23.02     | 12.21     |
|                                                       | 06/05    | 2779 / 4500 (61.76%)         | 549 / 2779 (19.76%)          | 383 / 549 (69.76%)      | 383 / 4500 (8.51%)          | 14.33     | 22.34     | 10.68     |

# Tanaka Corpus Test Data

\|\| Changes \|\| Date \|\| Parse Coverage \|\| Transfer Coverage \|\|
Generation Coverage \|\| End-to-End Coverage \|\| BLEU \|\| Oracle \|\|
F1 \|\|

|                                                                             |          |                              |                              |                         |                             |           |           |           |
|-----------------------------------------------------------------------------|----------|------------------------------|------------------------------|-------------------------|-----------------------------|-----------|-----------|-----------|
| -0902DICT, +0TGT                                                            | 09/05/18 |                              |                              |                         |                             |           |           |           |
| -TERG, -TERGDICT, +0902, + 0902DICT                                         | 09/05/18 | **3616** / 4500 (**80.36%**) | 1602 / 3616 (44.30%)         | 634 / 1602 (39.58%)     | 634 / 4500 (14.09%)         | 15.07     | 21.77     | 14.56     |
| +TERG, +TERGDICT                                                            | 09/05/16 | **3616** / 4500 (**80.36%**) | 1549 / 3616 (42.84%)         | 559 / 1549 (36.09%)     | 559 / 4500 (12.42%)         | 14.04     | 19.76     | 13.18     |
| +SVN                                                                        | 09/05/14 | **3616** / 4500 (**80.36%**) | 1555 / 3616 (43.00%)         | 655 / 1555 (42.12%)     | 655 / 4500 (14.56%)         | **16.08** | 22.44     | 15.28     |
| +SEMI, +T5000, +BOOT, +RELATIONAL\_N2, +TAME, +NAKEREBA, +MOSES, +CVS\_HEAD | 11/11    | 3500 / 4499 (77.80%)         | **1658** / 3500 (**47.37%**) | **871** / 1658 (52.53%) | **871** / 4499 (**19.36%**) | 15.04     | 22.07     | **16.93** |
| +CVS, +LMC                                                                  | 10/30    | 3506 / 4500 (77.91%)         | 983 / 3506 (28.04%)          | 662 / 983 (67.34%)      | 662 / 4500 (14.71%)         | 13.66     | **24.01** | 14.17     |
| +NO\_AMBIGUOUS\_V3, +GEN2, +GEDICT2, +RELATIONAL\_N                         | 10/25    | 3505 / 4499 (77.91%)         | 1011 / 3505 (28.84%)         | 677 / 1011 (66.96%)     | 677 / 4499 (15.05%)         | 12.97     | 23.99     | 13.93     |
| -UNKNOWN, +PN, +NO\_AMBIGUOUS\_V                                            | 10/19    | 3491 / 4500 (77.58%)         | 921 / 3491 (26.38%)          | 623 / 921 (67.64%)      | 623 / 4500 (13.84%)         | 13.32     | 23.66     | 13.58     |
| +UNKNOWN                                                                    | 10/13    | 3509 / 4499 (78.00%)         | 1255 / 3509 (35.77%)         | 805 / 1255 (64.14%)     | 805 / 4499 (17.89%)         | 11.66     | 20.68     | 14.12     |
| +WA                                                                         | 06/27    | 3490 / 4500 (77.56%)         | 865 / 3490 (24.79%)          | 595 / 865 (68.79%)      | 595 / 4500 (13.22%)         | 13.03     | 22.70     | 13.12     |
| +VN3                                                                        | 06/21    | 3487 / 4500 (77.49%)         | 859 / 3487 (24.63%)          | 578 / 859 (67.29%)      | 578 / 4500 (12.84%)         | 12.01     | 22.67     | 12.41     |
| +PET, +PMODEL                                                               | 06/18    | 3486 / 4499 (77.48%)         | 885 / 3486 (25.39%)          | 584 / 885 (65.99%)      | 584 / 4499 (12.98%)         | 12.01     | 22.01     | 12.48     |
| -NO\_SPURIOUS                                                               | 06/17    | 2939 / 4500 (65.31%)         | 757 / 2939 (25.76%)          | 507 / 757 (66.97%)      | 507 / 4500 (11.27%)         | 12.04     | 21.36     | 11.64     |
| +GEN, +GEDICT, +VN, +STRICT\_N, +STRICT\_V, +NO\_SPURIOUS                   | 06/16    | 3005 / 4500 (66.78%)         | 804 / 3005 (26.76%)          | 514 / 804 (63.93%)      | 514 / 4500 (11.42%)         | 12.03     | 21.35     | 11.72     |
| +IF/THEN                                                                    | 06/09    | 2764 / 4500 (61.42%)         | 720 / 2764 (26.05%)          | 494 / 720 (68.61%)      | 494 / 4500 (10.98%)         | 12.00     | 21.34     | 11.47     |
| +HAND, +SYNC                                                                | 06/07    | 2764 / 4500 (61.42%)         | 698 / 2764 (25.25%)          | 488 / 698 (**69.91%**)  | 488 / 4500 (10.84%)         | 12.00     | 21.00     | 11.39     |
| +PRO                                                                        | 06/05    | 2764 / 4500 (61.42%)         | 572 / 2764 (20.69%)          | 398 / 572 (69.58%)      | 398 / 4500 (8.84%)          | 12.02     | 21.03     | 10.19     |

# System Changes Legend

|                       |                                                                                                                                                                                                                        |
|-----------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **0TGT**              | allow rules where the target word doesn't appear in tc                                                                                                                                                                 |
| **0902DICT**          | rebuilt EDICT rules with 0902 TERG mrs rels                                                                                                                                                                            |
| **0902**              | reverted to 0902 tip TERG                                                                                                                                                                                              |
| **TERGDICT**          | rebuilt EDICT rules with TERG mrs rels                                                                                                                                                                                 |
| **TERG**              | switched to trunk ERG in ja2en.lisp                                                                                                                                                                                    |
| **SVN**               | updated to the logon svn branch                                                                                                                                                                                        |
| **CVS\_HEAD**         | updated the logon branch with cvs update -r HEAD                                                                                                                                                                       |
| **MOSES**             | added rules acquired from Moses' phrase table                                                                                                                                                                          |
| **NAKEREBA**          | added rules for nakerea/nai+to naranai/ikenai                                                                                                                                                                          |
| **TAME**              | added rules for ため and its many variations                                                                                                                                                                           |
| **RELATIONAL\_N2**    | fixed relational noun rules and added rules for embedding relational noun args                                                                                                                                         |
| **BOOT**              | updated bootstrapped rules from Tanaka Corpus and SLT06 data                                                                                                                                                           |
| **T5000**             | set transfer edges to 5,000                                                                                                                                                                                            |
| **SEMI**              | relaxed semi-test to (setf \*semi-test\* '(:predicates :properties))                                                                                                                                                   |
| **LMD**               | set language weights to 0.2/0.2/0.1/0.3/0.0/0.2                                                                                                                                                                        |
| **GIZA**              | added giza++ alignment models for jaen                                                                                                                                                                                 |
| **LMC**               | set language model weights in .tsdbrc to 0.2/0.2/0.1/0.5                                                                                                                                                               |
| **CVS**               | updated LOGON CVS on 2008/10/28                                                                                                                                                                                        |
| **T10000**            | increased transfer edges to 10,000                                                                                                                                                                                     |
| **RELATIONAL\_N**     | added a clean-up rule to insert ARG1s into relational nouns (\_n\_of,\_n\_for,\_n\_to,\_n\_about)                                                                                                                      |
| **NO\_AMBIGUOUS\_V3** | added なう and にる to ambiguous verb blacklist                                                                                                                                                                        |
| **GEDICT2**           | updated mtrs for Tanaka corpus generic entries                                                                                                                                                                         |
| **NO\_AMBIGUOUS\_V2** | updated ambiguous verb form blacklist and added to Jacy SVN                                                                                                                                                            |
| **GEN2**              | generic entries updated for new Tanaka corpus                                                                                                                                                                          |
| **NEW\_TANAKA**       | cleaned up version of Tanaka corpus                                                                                                                                                                                    |
| **NO\_AMBIGUOUS\_V**  | removed ambiguous verb entries from tanaka corpus unknown lexical entries. this includes potential forms of verbs like 買える for 買う and kana verb entries that cause particle ambiguity like でる, にる, はる, etc. |
| **PN**                | Proper noun rules like シェクスピア→Shakespeare                                                                                                                                                                        |
| **UNKNOWN**           | fixes to unknown word handling: reinstating common noun -&gt; proper noun coersion, stripping off \_rel, etc.                                                                                                          |
| **DISCOURSE**         | changes to the grammar adding \_d\_ discourse rels for wa, mo, etc.                                                                                                                                                    |
| **IN\_DOMAIN**        | include up to 3 translations where src and tgt are both in the training data                                                                                                                                           |
| **WA**                | fixes to wa and topicalization in grammar                                                                                                                                                                              |
| **VN3**               | apply VN handling rules after dictionary rules                                                                                                                                                                         |
| **VN2**               | added a FLAG.SUBSUMES check for args to VN handling                                                                                                                                                                    |
| **PMODEL**            | parsing model trained on Tanaka corpus                                                                                                                                                                                 |
| **PET**               | switched to PET for parsing Japanese                                                                                                                                                                                   |
| **CONJ**              | fixed conjunction\_mtr definition                                                                                                                                                                                      |
| **NO\_SPURIOUS**      | reduced spurious ambiguity by removing \_ga\_5\_rel,\_iru\_6\_rel,\_iru\_7\_rel from Japanese grammar                                                                                                                  |
| **STRICT\_V**         | added checks to make sure ARG0 is of type e for verb rules                                                                                                                                                             |
| **STRICT\_N**         | added checks to make sure ARG0 is of type x for noun rules                                                                                                                                                             |
| **VN**                | convert verbal nouns to nouns by stripping nominalization\_rel and converting ARG0 to x in preprocessing                                                                                                               |
| **GEDICT**            | added translation rules from Edict for generic entries                                                                                                                                                                 |
| **GEN**               | added generic entries to Japanese grammar for unknown words in Tanaka corpus                                                                                                                                           |
| **IF/THEN**           | fixed handling of \~eba／\~tara／\~nara -&gt; if/then                                                                                                                                                                  |
| **SYNC**              | synchronized rel names in grammar and handcrafted rules                                                                                                                                                                |
| **HAND**              | added handcrafted lexical items                                                                                                                                                                                        |
| **PRO**               | fixed pronoun handling                                                                                                                                                                                                 |

## Subgoal (2008-10)

-   900 sentences (20%): **253** to get from

    -   New lexicon (Edict+EDR, tanaka corpus P(E\|J))
    -   Empathy verbs
    -   Time expressions
    -   analyse by length
        -   reorder training set
