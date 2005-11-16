# Disclaimer

*This page, in its November 2005 form, is largely pasted from a
LOGON-internal document and will require further editing and updating to
be fully useful.*

# Overview

it looks like we have everything that is required to obtain a copy of
the LOGON demonstrator source tree and run (various parts of) it now. i
just successfully completed the following procedure, working remotely at
UiB, and would welcome experience reports from others. the whole thing
is a fairly complex set-up, hardly tested, and not documented. hence, it
might make sense for the slightly more technical people to go first, to
help iron out remaining difficulties ... :-).

in general, remember that (for the time being) the following are
prerequisites: (i) a suitable Intel x86 machine running RedHat
Enterprise Linux 3.x or 4.x (or a comparable Linux distribution), (ii) a
license agreement for the XLE, (iii) an Allegro Common Lisp license. it
may also be possible that a specific Motif library (an optional package
in RedHat) may be required; in case of problems, feel free to contact oe
and paul, but also check with your local system administration, if you
suspect your set-up may not match the requirements above.

everything comes through CVS (Concurrent Versioning System), hence there
are a few first-time only steps.

# (0) Authenticating with the LOGON CVS Server

execute the following from a shell, one command (i.e. one line) at a
time:

      touch ~/.cvspass
      cvs -d :pserver:oe@cvs.emmtee.net:/logon/CVS login

where you should substitute your own workspace user id for oe in the
above and use your LOGON workspace password. CVS will record your
account information, so that you should not have to do the login step
more than once.

# (1) Obtaining the Full Source Tree from CVS

Again, working from a shell prompt:

      cd ~
      cvs -d :pserver:oe@cvs.emmtee.net:/logon/CVS checkout logon

will create a new subdirectory logon/ in your home directory (aka \~)
and retrieve a large number of files. it goes without saying that you
have used your own user id instead of oe again.

# (2) Adjusting your Account Settings for LOGON Parameters

edit the file \~/.bashrc (your shell start-up configuration file) and
add the following towards the end:

      #
      # include LOGON-specific settings
      #
      LOGONROOT=~/logon
      if [ -f ${LOGONROOT}/dot.bashrc ]; then
        . ${LOGONROOT}/dot.bashrc
      fi

save the file; then edit \~/.emacs (the standard editor configuration
file) and add:

      ;;;
      ;;; LOGON-specific settings
      ;;;
      (if (getenv "LOGONROOT")
        (let ((logon (substitute-in-file-name "$LOGONROOT")))
          (if (file-exists-p (format "%s/dot.emacs" logon))
             (load (format "%s/dot.emacs" logon) nil t t))))

save this file too, then log out and back in (so that changes to the
start-up files can take effect).

# (3) Running the LOGON Core

for ease of interaction, running various LOGON components will be
through emacs(1), the standard editor. start emacs and type:

      M-x logon RET

if the command sounds cryptic, get some help on emacs(1).

two new windows should pop up, one labelled *LKB Top*, the other
labelled *\[incr tsdb()\] podium* --- great news!

ideally, you will see a number of entries in the body of the \[incr
tsdb()\] podium window; select (by clicking once):

      gold/norgram/mrs

and try *Browse \| Results* from the menu. in the new window that opens,
double-click on one of the red numbers in the column labelled MRS; the
LKB MRS browser should pop up, and the *Previous* and *Next* buttons
navigate through results in case of multiple MRSs.

# (4) Running the XLE as a Client to \[incr tsdb()\]

we will add instructions for running the XLE interactively later; for
now, the most important is to enable helge and victoria to test new
versions of the grammar, using the \[incr tsdb()\] profiler. for the
LOGON XLE wrapper (i.e. MRS extraction), you will need the devel.lic
file that contains the Allegro Common-Lisp license for your site. copy
devel.lic into the directory

      $LOGONROOT/franz/linux

and then confirm that the Lisp starts up:

      cd $LOGONROOT/franz/linux
      ./alisp -I base.dxl

if it does, get out again (evaluating :exit) and try the following in
the LOGON session in your emacs(1), i.e. the emacs(1) buffer named
\*common-lisp\*

      (tsdb :cpu :norgram :file t)

imagine this worked, then \[incr tsdb()\] would now print encouraging
messages about loading the XLE, MRS code, and LOGON analysis wrapper;
finally, it might report something like:

        wait-for-clients(): `decentius' registered as tid <262156>.

which indicates that the XLE client is now ready batch parse under
\[incr tsdb()\] control. consult the (incomplete and slightly
out-of-date) \[incr tsdb()\] User Manual on the workspace for a sample
session; feel free to ask for more specific advice, should you get this
far!

--- for those that have used \[incr tsdb()\] before, there probably was
a \~/.tsdbrc file already, and you will have to merge in (or adapt) the
contents of:

      $LOGONROOT/dot.tsdbrc

to your needs.

# (5) Other LOGON Components --- Transfer & Generation

are there too (and in use by some already), but i will defer
instructions on their use until the whole process has stabilized a
little more.
