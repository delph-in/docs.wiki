# Disclaimer

*This page, in its November 2005 form, is largely pasted from a
LOGON-internal document and will require further editing and updating to
be fully useful.*

# Overview

The entire LOGON source code and resources tree is controlled through
CVS (Concurrent Versioning System). General CVS information is available
here (also, try cvs --help and man cvs):

-   <http://www.cvshome.org/docs/manual/cvs-1.11.12/cvs.html>

In the essence, CVS keeps track of all developments regarding LOGON
sources (which, in the following I will use to refer to both code and
linguistic resources) and assists LOGON participants and users in
obtaining and managing their own copies. All changes are versioned, such
that it is easy (for anyone) to go back to earlier versions or even
obtain multiple copies, corresponding to different system versions (say,
an earlier, stable version which we want to keep around for demo
purposes). In the world of CVS, it is important to distinguish between
the central storage ---called the CVS repository and held on
cvs.emmtee.net (at UiO)---and ones own private copy---on a local
disk---of repository contents.

# Obtaining an Initial Copy of LOGON Sources

as detailed in my 19-dec-03 notes in the System Updates discussion on
the LOGON workspace, all workspace users have access to the LOGON CVS
repository using their workspace user id and password. in the following
i will comment on some of the more relevant CVS operations and refer to
individual commands as, for example, the
login' cvs(1) sub-command (where the cvs(1) is the Un\*x convention of reminding us of the availability of the man
cvs' on-line help, because CVS is documented in section 1 of the Un\*x
man(1) page collection). as a first-time step, the \`login' sub-command
autheticates a new user with the CVS server and records the password (in
encrypted form) in a file in your home directory. it would be nice to
believe that most people have completed this step by now.

walking through my 19-dec-03 notes, the next CVS operation you are asked
to execute is the checkout' cvs(1) sub-command. checkout logon' will
create a new subdirectory called
logon' in the current directory (typically your home directory). the initial checkout'
can take quite a while: as of today we have some ten thousand files in
the LOGON source tree, totaling around 320 mbytes. also, remember that
by default access to
cvs.emmtee.net' is only provided to IP addresses on the NTNU, UiB, and UiO networks. the new logon'
directory is the root of the LOGON source tree, and we will often refer
to it as $LOGONROOT. its top-level contents (as of today) will look
somewhat like the following:

      drwxr-xr-x    2 oe       hf           4096 Feb 12 03:36 CVS
      -rw-r--r--    1 oe       hf           2859 Jan 28 15:23 dot.bashrc
      -rw-r--r--    1 oe       hf             37 Dec 18 21:22 dot.cvsrc
      -rw-r--r--    1 oe       hf           4644 Jan 12 11:08 dot.emacs
      -rw-r--r--    1 oe       hf              0 Dec 18 20:27 dot.pvm_hosts
      -rw-r--r--    1 oe       hf           1155 Jan  5 12:47 dot.tsdbrc
      drwxr-xr-x    4 oe       hf           4096 Feb 12 03:35 franz
      drwxr-xr-x    5 oe       hf           4096 Feb 12 03:36 lingo
      -rw-r--r--    1 oe       hf            203 Jan  7 14:59 Makefile
      drwxr-xr-x    4 oe       hf           4096 Feb 12 03:36 ntnu
      drwxr-xr-x    5 oe       hf           4096 Feb 12 03:36 parc
      drwxr-xr-x    4 oe       hf           4096 Feb 12 03:36 uib
      drwxr-xr-x    5 oe       hf           4096 Feb 12 03:36 uio

there are a couple of system files (starting in dot.), a directory that
CVS uses for its internal record keeping, and then a set of directories
organized by provider, i.e. one for each of the three participating
universities plus franz, lingo, and parc for external resources (where
NorGram resides in parc, rather than uib).

# Updating the Local Copy to Reflect Changes Made by Others

with increasing frequency, developers will announce new versions of
NorGram, the NoEn transfer grammar, ERG, XLE, transfer component, LKB
generator, you name it on the workspace. at the time of each
announcement, the new version has been submitted to the CVS repository
(see below for details on the submission procedure), but it is up to
each end user to bring their local copy up-to-date against the
repository. the most straightforward procedure for obtaining all changes
that have been made to the repository since the previous checkout or
update is the following: in $LOGONROOT (e.g. the directory \~/logon/ for
typical users), execute the following:

      cvs -q update

the update cvs(1) sub-command will synchronize all files in the current
directory and all sub-directories with the repository, i.e. it will see
to it that the local copy reflects the current state of the repository.
update like all cvs(1) sub-commands can be executed in any of the
CVS-controlled subdirectories: to selectively update [NorGram](/NorGram)
only, say, one could change into the parc/pargram/norwegian/
subdirectory (using the shell command cd(1)) and invoke cvs update
there. alternatively, the path to update can be supplied as an argument
to the update sub-command, so that, for example, the following (when
executed from within the $LOGONROOT directory)

      cvs -q update parc/pargram/norwegian

will have the same effect of only updating NorGram, i.e. acts as if one
used cd(1) first to change into the particular subdirectory and then
invoked \`update' without arguments there.

update will print messages like the following:

      M dot.emacs
      P ntnu/noen/Version.lsp
      P ntnu/noen/mrs.tdl
      P ntnu/noen/test.mtr
      M parc/Makefile

where the P (or sometimes U) indicates that the repository version was
newer than my local copy, and that those changes have been propagated
into my local copy (in the above example i received three new files of
the NoEn transfer grammar). the M, on the other hand, indicates that i
have locally modified my copy and have yet to submit those changes back
to the repository.

in all likelihood this is about all you will experience for the first
few years. there is, however, a third possibility when updating, viz.
that someone has submitted a newer version to a file in the repository
that, at the same time, you have changed locally (this is what the
*concurrent* in CVS means: several people working on the same resource
in parallel). with both pending changes in the repository and local
changes to the same file, CVS will *attempt* to merge both sets of
changes into a single file, and as long as the changes affect different,
non-overlapping regions of the file it will typically be successful.
only in the unfortunate event that several people changed the same
region of the same file (e.g. revising the same lexical entry in a
grammar) in parallel, CVS will be unable to automatically merge changes
and signal what is called a conflict:

      C ntnu/noen/lkb/script

in this case, the update will put both sets of changes into the local
copy of the file and bracket them by bright red flags, like this:

      <<<<<<< script
        (lkb-pathname (parent-directory) "tur.mtr")
        (lkb-pathname (parent-directory) "names.mtr"))
        "test")
      =======
        (lkb-pathname (parent-directory) "tur.mtr"))
       "core transfer phase")
      >>>>>>> 1.2

where the part above the ======= is what was in my local file, and the
part below is the change that had been submitted to the repository in
the meantime. conflicts require manual resolution, i.e. a developer
needs to decide that ones own changes were right and the changes made by
whoever else wrong, and then edit the file accordingly to either delete
the other version (plus the conflict red flags, including the
&lt;&lt;&lt;&lt;&lt;&lt;&lt; and &gt;&gt;&gt;&gt;&gt;&gt;&gt; lines) or
manually combine both changes into one. it is very bad style to blindly
supersede changes made by others during conflict resolution.

# Submitting Changes to the Repository

while a number of LOGON users will be content using CVS exclusively to
*receive* LOGON software and updates, developers will make revisions to
the parts for which they are responsible and, at regular intervals, will
want to *release* their latest changes, i.e. submit them to the
repository so that others can obtain them (using cvs(1) update once
again). in fact, by default most CVS accounts are read-only, and only
component maintainers will have the ability to write to the repository;
this is primarily to protect us from accidental submissions.

before submitting a set of local changes, many developers find it
reassuring to review what they have changed. cvs(1) can help in that
assessment by means of its diff sub-command. diff, like all CVS
commands, can be invoked in any subdirectory to apply to all files and
subdirectories from there, or be given an argument to operate on just an
individual file or directory. for example, earlier we noticed that i
seem to have a local modification to parc/Makefile, so to learn more
about what i changed i might say (in my $LOGONROOT directory):

      cvs -q diff parc/Makefile

this will compare my local copy to the version from the repository where
i started. in this case, i see diff output like the following:

      Index: parc/Makefile
      ===================================================================
      RCS file: /logon/CVS/logon/parc/Makefile,v
      retrieving revision 1.13
      diff -i -w -r1.13 Makefile
      22c22
      <       $$CVS diff -iw | egrep -v 'CVS|LVS'
      ---
      >       $$CVS -q diff -iw | egrep -v 'CVS|LVS'
      37c37
      <           $$CVS diff -iw xle; \
      ---
      >           $$CVS -q diff -iw xle; \
      46c46
      <           $$CVS diff -iw pargram; \
      ---
      >           $$CVS -q diff -iw pargram; \

where the &lt; and &gt; lines indicate changes (*going out* and *coming
in*, in the sense that the &lt; is the original, and the &gt; one my
local change). in this case, i am about to add the -q option to all CVS
invocations in this file ... but never mind the specifics of the
example; see diff(1) for the general format used when comparing two
(versions of) files.

assuming i am happy with the diff output (which is really just a
reminder to myself about what i had changed locally), the way to submit
these changes to the repository is the commit sub-command to cvs(1). as,
say, helge wants to release a new version of the grammar to everyone (in
LOGON), he might say something like

      cvs -q commit -m "11-feb version of NorGram" parc/pargram/norwegian

given a file or directory argument, commit will make the local version
of that file (or all files in the specified directory) the new current
revision in the repository. CVS requires each commit (aka write to the
repository) to come with a change comment (the -m option in the above,
originally intended to make it easier to keep track of development
history). all change comments are recorded (and one day i may even
generate daily email to developers summarizing all CVS commits of that
day), but since we use the workspace for announcing and summarizing
changes in new revisions, i see no need to supply long-ish change
comments. but should you omit the -m option to a cvs(1) commit, it will
open a new editor, emacs(1) by default, and expect you to enter your
comment(s) in emacs(1), then save, and exit emacs(1), before the commit
can complete.

# Adding New Files or Directories to the Repository

by default, diff and commit will only operate on files already known to
CVS. hence, whenever you add a new file to your grammar or program, you
need to use the add sub-command to put new files under CVS control.
assume we had added a file mwe.mtr to the NoEn transfer grammar (which
resides in the ntnu/noen/ directory), then we would have to do the
following to release everything:

      cvs add ntnu/noen/mwe.tdr
      cvs commit -m "NoEn update: an additional MTR file" ntnu/noen

this will first make the new file known to CVS and then request that all
changes inside of ntnu/noen/ be submitted to the repository.

adding whole new directories is a little more subtle and, at this point
at least, should probably be left to paul or myself.

# Browsing CVS History: Going Back to Earlier Revisions

the log and history cvs(1) sub-commands summarize the revision history
of individual files or a directory; see the on-line documentation for
details. each intermediate version is recorded and will always be
available upon request (by default, all commands simply operate on the
latest or head revision). there are several ways of retrieving older
versions (e.g. for comparison to how things used to be when they still
worked), but maybe the most convenient is to specify the desired version
by date, e.g. (when executed from $LOGONROOT)

      cvs -q update -D 2003-12-24

will revert everything to the state of affairs we had at christmas,
including deletion of files from the local copy that were not in CVS
back then. to go back to the latest versions of everything, execute

      cvs -q update -A

where the -A (presumably for all) is required to undo the effect of
travelling back in time using -D.

# Summary and Outlook

CVS is a very common tool among distributed developer communities (many
people even use it when writing a paper jointly, particularly when there
is little time to wait for others to complete their changes before
making ones own :-). it would be impossible for us to have multiple
sites contribute to a common, emerging prototype in parallel without CVS
support (there are commercial alternatives, actually, and some people
argue that CVS does not have *enough* functionality; but see for
yourself). please, all, take the time to familarize with at least steps
(0) and (1) above and check the on-line documentation and man(1) pages
when in doubt. developers, i expect you will find diff, log, history, et
al. helpful over time. they allow us to track who did what (when and, in
a sense, why) and, like the workspace, aim to increase transparency
among us.
