# Overview

This page discusses the *Regular Expression Pre-Processor* (REPP), a
relatively simple finite-state device use to prepare textual input for
'deep' parsing (using DELPH-IN grammars).

This page was predominantly authored by [StephanOepen](StephanOepen),
who is its current maintainer. Please do not make substantial changes
unless you (a) are quite certain of the technical correctness of your
revisions and (b) believe strongly that your changes are compatible with
the general design aqnd recommended use patterns for the REPP machinery,
and the intentions of this page.

# An Example

# REPP Syntax

# History

REPP has evolved from a similar but undocumented device that was
available in the LKB since around 2003: the *Finite-State Pre-Processor*
(FSPP). Since its inception, FSPP has been availabe in two versions.
FSPP 1.0 was originally designed and (partially) implemented (as part of
the LKB) by [StephanOepen](StephanOepen) in early 2003, based on earlier
experience at the YY Corporation. In 2005, [BenWaldron](BenWaldron)
created a parallel FSPP implementation in the LKB, which we will refer
to as FSPP 2.0; this version added new functionality (notably
characterization and (S)MAF support; see the [SafFspp](SafFspp) page),
albeit at the cost of backwards compatibility with FSPP 1.0. Ben took
over FSPP maintenance in 2006 and enabled compiling FSPP into PET,
adding (partial) (S)MAF support to PET at the same time; however, due to
a limitation in the Embedded Common Lisp (ECL) system used in this
integration, FSPP 2.0 support in PET has no support for international
characters (aka UniCode). Since sometime in 2007, this line of
development has been unsupported.
