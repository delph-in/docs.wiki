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

The example makes use of three REPP *operators* (these are the at sign
@, the colon :, and the exclamation point !, i.e. the character in
column zero of actual rules) and the convention used for comments (lines
starting with a semicolon ; in column zero). Furthermore, empty lines
are ignored by the REPP reader. Besides these three operators (not
counting the comment marker), the following are valid REPP operators and
are discussed in more detail below: the hash mark \# (for group
formation), the left angle bracket &lt; (for file inclusion), and the
right angle bracket &gt; (for group calls).

# REPP Syntax

In the following, we will refer to a collection of pre-processing rules
as a REPP instance, or sometimes simply as a REPP. In the example above,
there are three rules, one for each line starting with the exclamation
point operator ! in column zero. The colon operator : does not specify a
string re-writing rule, but rather the pattern used to break up the
string (after re-writing) into a sequence of tokens; there cannot be
multiple usages of : within one REPP. Finally, the at sign operator @
records REPP meta-information, exclusively used for versioning. Like :,
there can be at most one @ declaration, but whether it is provided or
not has no bearing on actual processing.

REPP files use a simple, line-oriented format with relatively rigid
syntax. Non-empty lines must start with a valid REPP operator in column
zero. The operator is immediately followed by one or more operands, i.e.
the first operand starts from column 1. The exclamation point operator !
is the central element of string-level rewriting. Each ! rule provides
two operands, a *search* pattern and a *replacement* pattern. Both
patterns are *regular expressions* (REs; see below for the exact RE
syntax used in REPP), and the ! operator is the REPP equivalent of the s
command in text processing tools like sed(1) and perl(1). The first
operand seeks to match a sub-string of input; when matching succeeds,
the corresponding sub-string is deleted from the input, and the
*replacement* operand of the rule is inserted in its place. In other
words, REPP ! rules are string rewrite rules, and we can think of the
*search* operand as the left-hand (or input) side of each rule, and of
the *replacement* operand as the right-hand (or output) side. Operands
in REPP rules are separated by one or more tabulator characters, i.e.
the REPP reader applies the regular expression /\\t+/ (where,
conventionally, we use slashes to delimit regular expressions in running
text) to the string following the operator (everything starting from
column 1) to extract multiple operands. For the first ! rule in our
example above, thus, the left-hand side RE is /^(.+)$/, and the
right-hand side /▁\\1▁/.

There is a strict sequential order to the application of REPP rules,
determined by the order of appearance in the REPP definition file.
Unless requested specifically (see below for iterative groups), the REPP
processor makes a single pass through the rule set, i.e. each rule is
invoked exactly once. However, the left-hand side of a rule can of
course match multiple times against the current input, and in such cases
*all* matches are substituted in a single rule application. There is
'feeding and bleeding' among the rules, in the sense that the output of
one rule is given as input to the next rule. Therefore, at each point in
time, there is only one *current* string as the target for rule
applications. The original input string is re-written in a piecemeal
fashion, and once REPP processing has completed (i.e. the last of the
substitution rules has been invoked), the final string is broken up into
tokens according to the pattern specified as the argument of the colon
operator :.

# File Inclusion and External Group Calls

There are two mechanisms that facilitate modularization of REPP rule
sets. The left angle bracket operator &lt; requests textual inclusion of
a file; for example:

      <muri.rpp

When reading the line above, the contents of the file muri.rpp will be
inserted into the current REPP (at the current position).

A more flexible means of modularization is provided by the right angle
bracket operator &gt;, which we will refer to as an *external group
call*. The current ERG pre-processor, near its top, contains the
following lines:

      ;;
      ;; a set of `mark-up modules', often replacing mark-up character entitities
      ;; with actual UniCode characters (e.g. |&mdash;| or |---|), or just ditching
      ;; mark-up that has no bearing on parsing for now (e.g. most wiki mark-up).
      ;; these modules can be activated selectively by name in the REPP environment
      ;; or the top-level call into REPP.
      ;;
      >xml
      >latex
      >ascii
      >wiki

When reading a &gt; rule, it is expected that a separate REPP exists

# Named and Numbered Groups

# REPP Support in the LKB and \[incr tsdb()\]

# REPP Regular Expression Syntax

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
