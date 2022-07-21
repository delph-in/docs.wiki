# LOGOFF and Git On

*Migrating Legacy Projects to Git Repositories*

**Moderator:** Michael Goodman

## Background

The long-running Oslo Subversion and related servers, including the LOGON repository, are being phased out.
In order to preserve the projects and their history, we are looking for new hosts for the repositories.
As DELPH-IN has largely moved to GitHub, this is the default choice, however individual maintainers may choose to find their own hosting arrangement.
There was a similar discussion in the previous year (see [[VirtualInfrastructure]]), which covered many more topics, such as the migration of the wiki (which is complete, or very nearly so), and the mailing lists (which are now inaccessible; communication now happens on GitHub and the [DELPH-IN Discourse](https://delphinqa.ling.washington.edu/) site).
This discussion is about code migration.

## Identifying Projects

http://svn.delph-in.net/

* BURGER: http://svn.delph-in.net/burger/
* ERG: http://svn.delph-in.net/erg/
* KRG: http://svn.delph-in.net/krg/
* LKB: http://svn.delph-in.net/lkb/ OR http://svn.delph-in.net/trunk/lingo/lkb/ (?)
* LKB-FOS: http://svn.delph-in.net/lkb/branches/fos/ (spin off as separate project rather than a branch?)
* LUI: http://svn.delph-in.net/lui/
* REPP: http://svn.delph-in.net/repp/

Others?

## Migrating From Subversion To Git

