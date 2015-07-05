You can run INDRA using Answer Constraint Engine (ACE) (see
[AceTop](AceTop)).

INDRA can be compiled using the following command.

    $ ace -g ace/config.tdl -G ind.dat

When parsing sentences, the LUI (Linguistic User Interface) can be
invoked by using an option -l (see [AceOptions](AceOptions) and
[LkbLui](LkbLui)).

    $ ace -g ind.dat -l

You can use the YY mode for your input of parsing.

The MRS can be seen using an option -T to show MRSes and -f to format
each EP on its own line when printing MRSes. For example, to see the
MRSes for "anjing menggonggong":

    $ echo "anjing menggonggong" | ace -g ind.dat -Tf

Option -e is to generate all possible sentences from the MRSes.

    $ echo "anjing menggonggong" | ace -g ind.dat -Tf | ace -g ind.dat -e
