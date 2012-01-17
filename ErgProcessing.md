# Background

This page is intended as a collection of pointers related to *using* the
ERG (for parsing or generation), with an eye towards first-time users.
The page was initiated by [StephanOepen](StephanOepen), who intends to
maintain it over time. Seeing that it will be important for the
information provided here to be accurate and up-to-date, please be both
pedantic and careful in making (non-trivial) revisions.

# Parsing

To parse running text using the ERG, a number of tools are required. The
by far most straightforward way of installing a complete DELPH-IN
toolchain is through the so-called LOGON distribution (see the page
[LogonTop](LogonTop) for background). On any reasonably recent Linux
distribution (running on 32- or 64-bit x86 derivatives), do the
following:

      svn co http://svn.emmtee.net/trunk logon

For the full functionality of the LOGON tree, there is a certain amount
of first-time configuration, documented as Step (1) on the
[LogonInstallation](LogonInstallation) page. However, to just parse a
sequence of sentences, it should work to directly move on to running the
system:

      cd logon
      ./parse --binary --erg+tnt --best 1 --text /tmp/test.txt

Here, the assumption is that the file /tmp/test.txt provides a
newline-separated list of strings (using Un\*x-style newline
conventions), where each line will be fed to the parser for syntactic
analysis.
