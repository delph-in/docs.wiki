# Spanish Resource Grammar

## General information
Montserrat Marimon developed the Spanish Resource Grammar (see References).

## Setting up SRG
0. For now: Linux only, due to the FreeLing dependency, which is tricky to set up for a Mac OS.
1. Check out a copy of SRG from github: https://github.com/delph-in/srg. (Note: Do not use the older SVN copy because that would require extra steps.)
2. Install [freeling](https://nlp.lsi.upc.edu/freeling/index.php/node/30), picking the correct deb package for your ubuntu version. For example, for Ubuntu 20, pick freeling-4.2-focal-amd64.deb . 
3. To check the Freeling is working: try typing something like `analyze -f es.cfg` and then type in a Spanish sentence, like `El gato duerme`. You should see something like:

```
el gato duerme.
el el DA0MS0 1
gato gato NCMS000 1
duerme dormir VMIP3S0 0.989241
. . Fp 1
```  
4. An integrated mode of using SRG with Freling is work in progress. It will probably rely on a script which maps tags from Freeling with rules in the SRG using [YY input mode](https://github.com/delph-in/docs/wiki/PetInput#yy-input-mode). 

5. Make sure you have a recent version of [ACE](https://github.com/delph-in/docs/wiki/AceInstall) installed.

6. [Compile](https://github.com/delph-in/docs/wiki/AceUse#compiling-the-grammar) the grammar using ACE.

7. To try parsing one specific sentence (simply as an example), start ACE: `ace -g srg.dat -1Tf -y --yy-rules` and try the following input:

```
(42, 0, 1, <0:2>, 1, "mi" "mi", 0, "dp1css") (43, 1, 2, <4:8>, 1, "perro" "perro", 0, "ncms000") (44, 2, 3, <9:15>, 1, "dormir" "duerme", 0, "vmip3s0")
```

8. To use the graphical interface for the output, [install LUI](https://github.com/delph-in/docs/wiki/AceLui) and use the flag sequence -1Tlf instead of -1Tf in step 7 above.

## References
[Marimon 2010. The Spanish Resource Grammar.](https://aclanthology.org/L10-1411/)

[Marimon 2013. The Spanish DELPH-IN Grammar.](https://link.springer.com/article/10.1007/s10579-012-9199-7)