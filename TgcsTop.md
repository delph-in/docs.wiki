# TGCS: TDL Grammars in C-Sharp

A project to develop a system for processing DELPH-IN style TDL grammars
within the .NET and Mono runtime environments. So far, the system is
able to do the following:

-   Robustly tokenize TDL and read in grammars, providing precise
    indication of syntax errors;
-   Build the type system and efficiently calculate the greatest lower
    bound closure;
-   Unify types to compute minimal inference for the authored type
    hierarchy;
-   Load feature structures into an internal representation that is
    hoped to support efficient DAG unification;
-   Display feature structures in a embryonic style inspired by LUI.

\[<http://www.computational-semantics.com/webshare/20100613-demo.png>\]

## Abstract

### A new TDL parser and unification engine for the CLI

The Common Language Infrastructure (CLI, ECMA-335) is a modern standard
for architecting extensible, platform-independent software. Well-known
implementations include Mono and Microsoft's .NET Framework. These
relatively new environments enjoy the robust support of actively
developed software, and incorporate decades of research and best
practice experience in systems architecture and developer productivity.
In this status report, I present my work on a new unification engine for
DELPH-IN style TDL grammars, written in C\#. At this early stage, the
system is able to load the ERG and compute its greatest-lower-bound
(GLB) closure. In this step, a novel method improves on the Ait-Kaci
technique and reveals a suboptimal closure result produced by the LKB.
Informed by Pereira (1985), Wroblewski (1987), Tomabechi (1991), and
recent work by van Lohuizen, I also present an approach to the internal
representation of DAGs which is expected to minimize GC activity during
parsing. Finally, single-core performance having reached physical
limits, the focus in high-performance computing now concerns multi-core
processors. Accordingly, another goal of this project is to examine
opportunities for concurrent programming in the processing of analytical
grammars.
