# HOW TO install LKB (runtime binary)

\[largely copied from <http://www.delph-in.net/lkb/>\]

-   Check the system requirements (you need at least 128 MByte of memory
    and about 40 Megabytes of free disk space). On Linux, obtain and
    install [OpenMotif](/OpenMotif) 2.x if you don't already have it.

-   Make a new directory/folder (e.g., lkb) and download the appropriate
    LKB version from [LkbDownload](LkbDownload) into that directory.
    E.g.

    -   (Linux with [OpenMotif](/OpenMotif)) Download
        lkb\_linux.x86.32.tgz

    -   (Windows) Download lkb\_windows.tgz

    -   otherwise see the details on the ftp site.

    <!-- -->

    -   Please note that the versions at the top level of the directory
        are the *stable* ones: more recent versions will typically be
        available in the latest directory on the ftp site but they have
        not been so thoroughly tested (though may be required for extra
        functionality or support for newer OS releases by some users).

-   Uncompress and untar the LKB (for Windows, see
    [WinZip/PowerArchiver](/WinZip/PowerArchiver)).

-   Download lkb\_data.tgz and uncompress and untar. All example
    grammars for the ITFSG book are in src/data/itfs.

-   Create a new directory/folder for the temporary files that are
    created while the LKB is running:
    -   Windows: make a folder called C:\\tmp

    -   Linux or Solaris: make a directory called tmp in your home
        directory.

    -   (See the
        \["[LkbInstallationDetailed](/LkbInstallationDetailed)"\] if you
        need to use another location for the temporary directory.)

-   Start the LKB:
    -   Windows: doubleclick the LKB icon

    -   Linux or Solaris: use the command lkb in the appropriate
        directory, e.g.:

<!-- -->

     $ cd lkb/linux
     $ lkb &

-   A window called *LKB Top* should appear. You should be able to load
    a grammar by choosing the *Load/Complete Grammar ...* menu item and
    selecting the script file from a grammar directory (e.g.,
    src/data/itfs/g8gap/script).

In case of problems, first look at the detailed download instructions.
Also see [LkbFaq](LkbFaq). If you have [CommonLisp](/CommonLisp) and
want to try running the LKB source code, please see
[LkbCompilation](LkbCompilation).

See also:

-   [LkbEmacs](LkbEmacs): Intructions on interfacing the LKB to the
    emacs(1) editor.

-   \["[LkbLexDb](/LkbLexDb)"\]: Setting up and using a lexical database
    (optional).

-   [LkbLui](LkbLui): Linguistic User Interface (LUI) mode (optional).
