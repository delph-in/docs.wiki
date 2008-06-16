# Tanaka Corpus Development Data

|                        |       |                          |                         |                        |                         |            |            |
|------------------------|-------|--------------------------|-------------------------|------------------------|-------------------------|------------|------------|
| Changes                | Date  | Parse Coverage           | Transfer Coverage       | Generation Coverage    | End-to-End Coverage     | BLEU       | Oracle     |
|                        | 06/05 | 2779 / 4500 (61.76%)     | 549 / 2779 (19.76%)     | 383 / 549 (69.76%)     | 383 / 4500 (8.51%)      | 0.1433     | 0.2234     |
| +HAND, +SYNC           | 06/07 | 2779 / 4500 (61.76%)     | 662 / 2779 (23.82%)     | 478 / 662 (**72.21%**) | 478 / 4500 (10.62%)     | 0.1436     | 0.2302     |
| +IF/THEN               | 06/09 | 2779 / 4500 (61.76%)     | 679 / 2779 (24.43%)     | 487 / 679 (71.72%)     | 487 / 4500 (10.82%)     | **0.1470** | **0.2335** |
| +GEN                   | 06/14 | 3014 / 4500 (66.98%)     | 691 / 3014 (22.93%)     | 491 / 691 (71.06%)     | 491 / 4500 (10.91%)     | 0.1404     | 0.2300     |
| +STRICT\_N, +STRICT\_V | 06/14 | 3014 / 4500 (66.98%)     | 703 / 3014 (23.32%)     | 500 / 703 (71.12%)     | 500 / 4500 (11.11%)     | 0.1369     | 0.2264     |
| +GEDICT                | 06/15 | 3014 / 4500 (66.98%)     | 722 / 3014 (23.95%)     | 520 / 722 (72.02%)     | 520 / 4500 (11.56%)     | 0.1337     | 0.2231     |
| +SPURIOUS, +CONJ       | 06/15 | 3068 / 4500 (**68.18%**) | 777 / 3068 (**25.33%**) | 528 / 777 (67.95%)     | 528 / 4500 (**11.73%**) | 0.1336     | 0.2232     |
| -CONJ                  | 06/16 | 3068 / 4500 (**68.18%**) | 742 / 3068 (24.19%)     | 510 / 742 (68.73%)     | 510 / 4500 (11.33%)     | 0.1404     | 0.2264     |

# Tanaka Corpus Test Data

|                                                  |       |                          |                         |                        |                         |           |           |
|--------------------------------------------------|-------|--------------------------|-------------------------|------------------------|-------------------------|-----------|-----------|
| Changes                                          | Date  | Parse Coverage           | Transfer Coverage       | Generation Coverage    | End-to-End Coverage     | BLEU      | Oracle    |
|                                                  | 06/03 | 2764 / 4500 (61.42%)     | 662 / 2764 (23.95%)     | 464 / 662 (**70.09%**) | 464 / 4500 (10.31%)     | 10.00     | **21.67** |
| +PRO                                             | 06/05 | 2764 / 4500 (61.42%)     | 572 / 2764 (20.69%)     | 398 / 572 (69.58%)     | 398 / 4500 (8.84%)      | 12.02     | 21.03     |
| +HAND, +SYNC                                     | 06/07 | 2764 / 4500 (61.42%)     | 698 / 2764 (25.25%)     | 488 / 698 (69.91%)     | 488 / 4500 (10.84%)     | 12.00     | 21.00     |
| +IF/THEN                                         | 06/09 | 2764 / 4500 (61.42%)     | 720 / 2764 (26.05%)     | 494 / 720 (68.61%)     | 494 / 4500 (10.98%)     | 12.00     | 21.34     |
| +GEN, +GEDICT, +STRICT\_N, +STRICT\_V, +SPURIOUS | 06/16 | 3005 / 4500 (**66.78%**) | 804 / 3005 (**26.76%**) | 514 / 804 (63.93%)     | 514 / 4500 (**11.42%**) | **12.03** | 21.35     |

# System Changes Legend

|             |                                                                                                       |
|-------------|-------------------------------------------------------------------------------------------------------|
| **PRO**     | fixed pronoun handling                                                                                |
| **HAND**    | added handcrafted lexical items                                                                       |
| **SYNC**    | synchronized rel names in grammar and handcrafted rules                                               |
| **IF/THEN** | fixed handling of 〜えば／〜たら／〜なら -&gt; if/then                                                |
| **GEN **    | added generic entries to Japanese grammar for unknown words in Tanaka corpus                          |
| GEDICT      | added translation rules from Edict for generic entries                                                |
| STRICT\_N   | added checks to make sure ARG0 is of type x for noun rules                                            |
| STRICT\_V   | added checks to make sure ARG0 is of type e for verb rules                                            |
| SPURIOUS    | reduced spurious ambiguity by removing \_ga\_5\_rel,\_iru\_6\_rel,\_iru\_7\_rel from Japanese grammar |
| CONJ        | fixed conjunction\_mtr definition                                                                     |
