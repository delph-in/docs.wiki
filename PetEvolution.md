# Detailed Development Log of Code Changes

This page is intended as a relatively technical log of changes to the
PET source code, in a sense a condensed summary of the P4 revision
history. PET developers will likely find this information most
interesting, but it may also help some users to stay up-to-date on
latest PET development.

Please note that some of the PET parameters and functions mentioned in
these development logs refer to PET internals and might change in future
versions; documentation of new or experimental facilities here is
primarily targetting PET developers (or system integrators), thus it
seems important to maintain a conceptual distinction between the
\`official' PET interface (which remains to be better documented) and
system internals.

# Mon Feb 21 17:37:48 PST 2005

Change 875 by oe@lingo on 2005/02/22 02:16:07::

-   minor clean-up in build environment (uniform naming and comments).

# Thu Feb 17 13:53:50 PST 2005 (oe)

Change 871 by oe@mv on 2005/02/17 05:06:35::

-   (re-)enable interspersed applications of lexical rules with and
    without orthographemic effect (the latter often informally called
    inflectional) as is done in the LKB; at least the ERG makes use of
    this freedom, e.g. in a chain of lexical rules like dative shift
    plus past participle plus passivization. the change is relatively
    local in terms of code lines: give up the LEX\_TRAIT vs. INFL\_TRAIT
    distinction on items (although maintaining it to distinguish the two
    types of lexical rules) and use the record of remaining
    orthographemic steps to do as a filter on what can move on into the
    syntax instead. for grammars developed against the LKB, this change
    should only improve things.

Change 868 by oe@mv on 2005/02/15 07:49:08::

-   re-instante sorting results according to ME score after unpacking;
    move start of processing time accounting to the top of analyze(),
    such that input chart processing (including orthographemics) will be
    included in :tcpu (and thus :total); add new :mtcpu field for
    portion of :tcpu in input chart processing (everything will look
    slower by :mtcpu now) in \[incr tsdb()\], but wall clock time should
    more closely correspond to what is reported as processing time.

Change 867 by oe@mv on 2005/02/15 07:43:47::

-   incorporate \`comment pass-through' patch from eric nichols (NAIST)
    to

    optionally ignore input lines starting in either \#' or //'; fix
    some typos in output for \`-help' option; add timer to interactive
    test mode for orthographemic processing; integrate patch for tim
    baldwin, to use verbosity == 1 to request a complete chart dump for
    each input.

Change 866 by oe@mv on 2005/02/15 07:37:34::

-   add additional options to stipulate boundaries on orthographemic
    processing (see \`developers' archives of feb-05).
