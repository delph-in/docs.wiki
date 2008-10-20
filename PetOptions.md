# Overview

# flop Command-Line Options

# cheap Command-Line Options

\`-tok=(string\|yy\|yy\_counts\|xml\|xml\_counts)\`  
-   select input method (default string)

\`-yy\`  
-   YY input mode (highly experimental)

\`-packing\[=n\]\`  
-   set packing to n (bit coded; default: 7). The bits mean: selective
    unpacking, retro-active packing, pro-active packing and equi-active
    packing.

\`-verbose\[=n\]\`  
-   set verbosity level to n

\`-nsolutions\[=n\]\`  
-   find best n only, 1 if n is not given

\`-results=n\`  
-   print at most n (full) results. Difference with -nsolutions?

\`-timeout=n\`  
-   times out after n seconds

\`-limit=n\`  
-   maximum number of passive edges

\`-memlimit=n\`  
-   maximum amount of fs memory (in MB)

\`-no-shrink-mem\`  
-   don't shrink process size after huge items

\`-default-les\`  
-   enable use of default lexical entries

\`-compute-qc\[=file\]\`  
-   compute quickcheck paths (output to file, default /tmp/qc.tdl)

\`-qc-unif=n\`  
-   use only top n quickcheck paths (unification)

\`-qc-subs=n\`  
-   use only top n quickcheck paths (subsumption)

\`-tsdb\[=n\]\`  
-   enable \[incr tsdb()\] slave mode (protocol version = n)

\`-mrs\[=mode\]\`  
-   compute MRS semantics (in specified mode).

    Modes are **mrs**: MRS as text (default); **mrx**: MRS as xml;

    **rmrs**: MRS as text; **xml**: RMRS as xml

\`-no-filter\`  
-   disable rule filter

\`-no-chart-man\`  
-   disable chart manipulation

\`-no-online-morph\`  
-   disable online morphology

\`-no-fullform-morph\`  
-   disable full form morphology

\`-no-hyper\`  
-   disable hyper-active parsing

\`-no-derivation\`  
-   disable output of derivations

\`-rulestats\`  
-   enable tsdb output of rule statistics

\`-key=n\`  
-   select key mode (0=key-driven, 1=l-r, 2=r-l, 3=head-driven)

\`-comment-passthrough\[=1\]\`  
-   allow input comments (-1 to suppress output) comments are marked by
    a "\#" or "//" at the start of a line

\`-server\[=n\]\`  
-   go into server mode, bind to port \`n' (default: 4711)

\`-lattice\`  
-   word lattice parsing

\`-interactive-online-morph\`  
-   morphology only

\`-failure-print\`  
-   print failure paths

\`-log=\[+\]file\`  
-   log server mode activity to file' (+' appends)

\`-tsdbdump directory\`  
-   write incr\[tsdb\] item, result and parse files to directory

\`-jxchgdump directory\`  
-   write jxchg/approximation chart files to directory

\`-partial\`  
-   print partial results in case of parse failure

## More Detailed Information

### Packing and Unpacking

There are three kinds of packing: retro-active, pro-active and
equi-active. Turn all three on with -packing=7 (0111).

There are two kinds of unpacking (only for the SVN version as of
2006-10-20): exhaustive, selective. Exhaustive unpacking is the default.
Turn on selective unpacking with -packing=15. Note: -nsolutions must be
set to &gt;0 when using selective unpacking. Read
[PetSelectiveUnpacking](PetSelectiveUnpacking) for more details.
