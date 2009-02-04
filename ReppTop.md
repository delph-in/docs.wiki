# Overview

This page discusses the *Regular Expression Pre-Processor* (REPP), a
relatively simple finite-state device used to prepare textual input for
'deep' parsing (using DELPH-IN grammars).

This page was predominantly authored by [StephanOepen](StephanOepen),
who is the original REPP designer and current maintainer. Please do not
make substantial changes unless you (a) are quite certain of the
technical correctness of your revisions and (b) believe strongly that
your changes are compatible with the general design and recommended use
patterns for the REPP machinery, and the intentions of this page.

# An Example

Following are a few sample REPP rules, taken from the
\[<http://svn.delph-in.net/erg/trunk/tokenizer.rpp> REPP tokenizer\] of
the ERG. Note that, for display purposes, we show space characters in
REPP rules as the ▁ symbol (a lower one eighth bar), and tabulator
characters as → (a rightwards arrow).

      ;;
      ;; preprocessor rules versioning; auto-maintained upon SVN check-in.
      ;; 
      @$Date: 2009-01-29 09:10:22 +0100 (tor, 29 jan 2009) $

      ;;
      ;; tokenization pattern: after normalization, the string will be broken up at
      ;; each occurrence of this pattern; the pattern match itself is deleted.
      ;;
      :[▁\t]+

      ;;
      ;; pad the full string with trailing and leading whitespace; makes matches for
      ;; word boundaries a little easier down the road; also, squash multiple spaces
      ;; and replace tabulators with a space.
      ;;
      !^(.+)$→      →       →       →       →       →       →       ▁\1▁
      !▁+→   →      →       →       →       →       →       →       ▁
      !\t→   →      →       →       →       →       →       →       ▁

The example makes use of three REPP *operators* (these are @, :, and !,
i.e. the character in column zero of actual rules) and the convention
used for comments (lines starting with a semikolon ; in column zero).
Furthermore, empty lines are ignored when reading in REPP files.

# REPP Syntax

In the following, we will refer to a collection of pre-processing rules
as a REPP instance, or just a REPP. In the example above, there are
three rules, one for each line starting with the exclamation point ! in
column zero. The colon operator : does not specify a string re-writing
rule, but rather the pattern used to break up the string (after
re-writing) into a sequence of tokens; there cannot be multiple usages
of : within one REPP. Finally, the at sign operator @ records REPP
meta-information, exclusively used for versioning. Like :, there can be
at most one @ declaration, but whether it is provided or nor has no
bearing on actual processing.

# History and Outlook

REPP has evolved from a similar but undocumented device that was
available in the LKB since around 2003: the *Finite-State Pre-Processor*
(FSPP). Since its inception, FSPP has been availabe in two versions.
FSPP 1.0 was originally designed and (partially) implemented (as part of
the LKB) by [StephanOepen](StephanOepen) in early 2003, based on earlier
experience at the YY Corporation. In 2005, [BenWaldron](BenWaldron) (who
was part of the YY team too) created a parallel FSPP implementation in
the LKB, which we will refer to as FSPP 2.0; this version added new
functionality (notably characterization and (S)MAF support; see the
[SafFspp](SafFspp) page), albeit at the expense of backwards
compatibility with FSPP 1.0. Ben took over FSPP maintenance in 2006 and
enabled compiling FSPP into PET, adding (partial) (S)MAF support to PET
at the same time However, due to a limitation in the Embedded Common
Lisp (ECL) system used in this integration, FSPP 2.0 support in PET
provides no support for international characters (aka UniCode), which
nowadays limits its utility (in PET) severely. Since sometime in 2007,
this line of development has been unsupported.

In a sense, REPP can be viewed as FSPP 3.0, but we prefer coining a new
name to emphasize the conceptual and technological revisions. REPP, in a
sense, re-energizes some aspects of the FSPP design (which were not
implemented at the time) and incorporates characterization from FSPP
2.0. At the same time, REPP drops some earlier FSPP facilities, making a
number of simplifying assumptions that reflect the intervening years of
experience with the integration of 'deep' and 'shallow' processing
approaches.

Even though the transition from FSPP to REPP will require a moderate
amount of adaptation to existing pre-processor rules sets, we encourage
everyone to make the transition sooner rather or later. Future
development is expected to focus on REPP, including a native
implementation (with UniCode support) in PET.
