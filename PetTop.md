# Overview

The PET system for efficient processing of unification-based grammars is
an industrial strength implementation of the typed feature structure
formalism used in \[<http://www.delph-in.net> DELPH-IN\] grammars. PET
reads the exact same source files (modulo some configuration options) as
the \[<http://www.delph-in.net/lkb/> LKB\] grammar development
environment and produces identical results. In a nutshell, PET can be
viewed as a high-efficiency batch processing and application delivery
engine, while the LKB mainly targets interactive grammar development.

PET was originally developed by [UlrichCallmeier](/UlrichCallmeier) at
DFKI GmbH and Saarland University, and some of its design is documented
in his \[<http://www.coli.uni-sb.de/~uc/thesis/thesis.pdf> 2001 MSc
thesis\]. The software subsequently served to build a commercial email
auto response product (by YY Technologies, Mountain View, CA), ported to
Windows NT, generally \`hardened' (eliminating memory leakage,
increasing robustness to exceptional situations, et al.), and extended
in functionality and interfaces (including UniCode support, unknown word
support, server and API library modes, lattice input, and initial MRS
support); most of this work was done by Ulrich with some help from
[StephanOepen](StephanOepen) and [BerndKiefer](BerndKiefer) (of DFKI).
As part of the EU-funded \[<http://www.project-deepthought.net/> Deep
Thought\] project, Ulrich and Stephan later added support for
subsumption-based ambiguity factoring (giving a significant improvement
in parsing efficiency for long inputs), facilities to rank alternate
parses according to a statistical (Maximum Entropy) parse selection
model (which, typically, one would obtain using the
\[<http://www.delph-in.net/redwoods> Redwoods\] tools and a
hand-constructed treebank), and the ability to compile in the
(Common-Lisp) MRS code base also used in the LKB, thus enabling output
of (R)MRSs in various standard formats.

Towards the end of 2003, Ulrich retired from active PET development, and
Bernd has since been the main developer (with occassional help from
others, specifically [FrederikFouvry](FrederikFouvry) of Saarland
University and Stephan). PET has seen a range of substantial additions
in functionality since, including the ability to add (leaf) types at
run-time, output fragmentary analysis hypotheses in case of parse
failures, and an XML-based input format that generalizes the
lattice-oriented YY input mode.

# Obtaining PET

As of February 2005, PET distributions still somewhat reflect its
development history, and there are three branches of source code (in
principle) available to users: the *main*
\[<http://www.dfki.de/~kiefer/pet-0.99.7.tar.gz> branch\] (maintained by
Bernd) is the current head revision and includes all of the latest code
additions; a branch called *stable* preserves the state of the world as
of November 2003 (for the transitory phase); and a branch called *oe*
(maintained by Stephan) provides some conservative extensions over
*stable* but does not include any of the more recent additions. Source
\[<http://www.delph-in.net/ftp/pet/> snapshots\] of the latter two
branches are available, but users are encouraged to migrate to the
*main* revision. We plan to further consolidate branches and eventually
have all PET users work off the head revision. For the time being,
development of the German and Japanese grammars is against the *main*
version of PET already, while the ERG continues to be developed on the
*oe* branch for a little while; although, in principle, all versions
implement the same formalism, individual grammars may take advantage of
facilities only available in specific PET revisions. Hence, we suggest
users choose appropriately, but encourage all new users to start off
from the *main* branch. The descriptions of individual revisions provide
more detailed information on [PetEvolution](PetEvolution) at the source
code level.

# Compiling and Installing PET

# Running PET

# Tips and Tricks
