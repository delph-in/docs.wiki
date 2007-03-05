# Disclaimer

*This page, in its November 2005 form, is largely pasted from a
LOGON-internal document and will require further editing and updating to
be fully useful.*

# Overview

It looks like we have everything that is required to obtain a copy of
the LOGON demonstrator source tree and run (various parts of) it now. I
just successfully completed the following procedure, working remotely at
UiB, and would welcome experience reports from others. The whole thing
is a fairly complex set-up, hardly tested, and not documented. Hence, it
might make sense for the slightly more technical people to go first, to
help iron out remaining difficulties ... :-).

In general, remember that (for the complete Norwegian-English system)
the following are prerequisites: (i) a suitable Intel x86 machine
running RedHat Enterprise Linux 3.x or 4.x (or a comparable Linux
distribution), (ii) a license agreement for the XLE, (iii) an Allegro
Common Lisp license. In case of problems, feel free to contact oe, but
also check with your local system administration, if you suspect your
set-up may not match the requirements above.

For project members, everything comes through CVS (Concurrent Versioning
System), hence there are a few first-time only steps. For external
users, the core of the LOGON MT architecture is available for public
download too; due to licensing restrictions on the XLE, the Norwegian
analysis component is not included in the non-CVS distribution. To
perform an open-source installation, skip the first two, CVS-specific
steps in the procedure laid out below.

# (0) Authenticating with the LOGON CVS Server

Execute the following from a shell, one command (i.e. one line) at a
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
and retrieve a large number of files. It goes without saying that you
have used your own user id instead of oe again.

For the LOGON XLE wrapper (i.e. MRS extraction), you will need the
devel.lic file(s) that contains the Allegro Common-Lisp license for your
site. Depending on your platform (32- vs. 64-bit) and the license, copy
devel.lic into the appropriate directory:

      $LOGONROOT/franz/linux.x86.32
      $LOGONROOT/franz/linux.x86.64

and then confirm that the Lisp starts up; for example"

      cd $LOGONROOT/franz/linux.x86.32
      ./alisp -I base -e "(excl:exit)"

# (1) Obtaining a (Reduced) Tree by Public Download

Regular snapshots of the open-source components of the LOGON tree are
available for \[<http://www.emmtee.net/ftp> public download\]. The
public version of the LOGON tree includes all resources contributing to
the MT set-up that are freely licensed. This includes the LKB and
[itsdb](/itsdb), the LOGON transfer component, the [itsdb](/itsdb)
machine learning and experimentation tools, the general MT architecture,
including several command-line scripts, the ERG, JaCY, GG, and various
transfer grammars, the LOGON development corpus and a number of test
suites (both in ASCII and [itsdb](/itsdb) skeleton forms), plus
configuration files. Also, the package includes license-free run-time
binaries for Linux (x86 and AMD64), combined with pre-compiled versions
of other tools (e.g. PET, TADM, and SVMlight) for these platforms.

While for the time being there is no installer script, grab at least the
files logon\_general.tgz and logon\_linux\_x86\_32.tgz. For AMD64
platforms, also add the archive logon\_linux\_x86\_64.tgz (but note that
the 32-bit binaries are also required). When unpacked, these archives
will create a LOGON source tree near-identical to what can be retrieved
via the project-internal CVS server.

For the 64bit version, you also need the 32bit compatibility libraries,
and possibly some other libraries, such as libmotif and gtk1.2 to get
yzlui working. On Ubuntu 6.10 you can get them with:

    sudo apt-get install ia32-libs lib32gcc1 lib32stdc++6 libmotif3 libgtk1.2

# (2) Adjusting your Account Settings for LOGON Parameters

Edit the file \~/.bashrc (your shell start-up configuration file) and
add the following towards the end:

      #
      # include LOGON-specific settings
      #
      LOGONROOT=~/logon
      if [ -f ${LOGONROOT}/dot.bashrc ]; then
        . ${LOGONROOT}/dot.bashrc
      fi

Save the file; then edit \~/.emacs (the standard editor configuration
file) and add:

      ;;;
      ;;; LOGON-specific settings
      ;;;
      (if (getenv "LOGONROOT")
        (let ((logon (substitute-in-file-name "$LOGONROOT")))
          (if (file-exists-p (format "%s/dot.emacs" logon))
             (load (format "%s/dot.emacs" logon) nil t t))))

Save this file too, then log out and back in (so that changes to the
start-up files can take effect).

# (3) Running the LOGON Core

For ease of interaction, running various LOGON components will be
through emacs(1), the standard editor. Start emacs and type:

      M-x logon RET

If the command sounds cryptic, get some help on emacs(1).

Two new windows should pop up, one labelled *LKB Top*, the other
labelled *\[incr tsdb()\] podium* --- great news!

Ideally, you will see a number of entries in the body of the \[incr
tsdb()\] podium window; select (by clicking once):

      gold/norgram/mrs

and try *Browse \| Results* from the menu. in the new window that opens,
double-click on one of the red numbers in the column labelled MRS; the
LKB MRS browser should pop up, and the *Previous* and *Next* buttons
navigate through results in case of multiple MRSs.

# (4) Interactive Development
