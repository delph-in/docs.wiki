# Overview

# flop Command-Line Options

# cheap Command-Line Options

-   -nsolutions\[=n\] find best n only, 1 if n is not given

-   -verbose\[=n\] set verbosity level to n

-   -limit=n maximum number of passive edges

-   -memlimit=n maximum amount of fs memory (in MB)

-   -no-shrink-mem don't shrink process size after huge items

-   -no-filter disable rule filter

-   -qc-unif=n use only top n quickcheck paths (unification)

-   -qc-subs=n use only top n quickcheck paths (subsumption)

-   -compute-qc\[=file\] compute quickcheck paths (output to file,
    default /tmp/qc.tdl)

-   -mrs\[=mode\] compute MRS semantics (in specified mode)

-   -key=n select key mode (0=key-driven, 1=l-r, 2=r-l, 3=head-driven)

-   -no-hyper disable hyper-active parsing

-   -tsdb\[=n\] enable \[incr tsdb()\] slave mode (protocol version = n)

-   -no-derivation disable output of derivations

-   -rulestats enable tsdb output of rule statistics

-   -no-chart-man disable chart manipulation

-   -default-les enable use of default lexical entries

-   -lattice word lattice parsing

-   -server\[=n\] go into server mode, bind to port \`n' (default: 4711)

-   -yy YY input mode (highly experimental)

-   -failure-print print failure paths

-   -interactive-online-morph morphology only

-   -no-online-morph disable online morphology

-   -no-fullform-morph disable full form morphology

-   -packing\[=n\] set packing to n (bit coded; default: 7)

-   -log=\[+\]file log server mode activity to file' (+' appends)

-   -comment-passthrough\[=1\] allow input comments (-1 to suppress
    output)
