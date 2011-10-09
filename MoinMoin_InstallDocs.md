This HTML page contains the basic install docs that can be found on
<http://moinmaster.wikiwikiweb.de/MoinMoin/InstallDocs>. It contains all
necessary information to get your wiki up and running, even without
being online. If you have a permanent internet connection, you might
want to browse the docs on the HelpOnInstalling page, which might
contain more up-to-date information.

After following the procedures on this page, you should have a working
wiki and can browse the rest of the online docs there.

## How to install your own MoinMoin Wiki

This page describes the installation procedure applying to
[MoinMoin](http://moinmaster.wikiwikiweb.de/MoinMoin "MoinMaster")
version 1.1 and up. In the next section, there is a list of real-world
[Installation Scenarios](/MoinMoin/InstallDocs#installscenarios) that
help you to understand how to apply the instructions in different
environments.

[Basic Installation](/MoinMoin/InstallDocs#basic-install) explains the
"setup.py" step of the installation in more detail. This applies equally
to all scenarios, and you should read it before trying a live
installation.

[Trouble-shooting](/MoinMoin/InstallDocs#trouble-shooting) helps with
fixing any general problems you might encounter, which apply to any
installation platform.

After a successful installation, you might want to read more about
configuration and other options that you, as the wiki administrator, can
set up.
[HelpOnAdministration](http://moinmaster.wikiwikiweb.de/HelpOnAdministration "MoinMaster")
contains links to pages that cover these topics. Especially, the
[HelpOnConfiguration](http://moinmaster.wikiwikiweb.de/HelpOnConfiguration "MoinMaster")
and
[HelpOnUpdating](http://moinmaster.wikiwikiweb.de/HelpOnUpdating "MoinMaster")
pages provide additional information regarding wiki setup and
maintenance.
[MoinMoinWinCvs](http://moinmoin.wikiwikiweb.de/MoinMoinWinCvs "MoinMoin")
and
[MoinMoinUnixCvs](http://moinmoin.wikiwikiweb.de/MoinMoinUnixCvs "MoinMoin")
describe how to run your wiki using the current development version from
the [SourceForge](http://moinmoin.wikiwikiweb.de/SourceForge "MoinMoin")
CVS repository.

|                                                                                                                                                                                                                                                                                                                                                                          |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Please **make sure** that you do **not** accidently put your wiki's **data/** directory under a directory directly accessible by your web server (like below document root). Or at least forbid your web server serving anything below data/ to a user - this is neither needed nor wanted! Your web server needs to serve moin.cgi and the stuff below htdocs **only**. |

### Sample Installation Scenarios

The following links lead you to concrete examples of installation
sessions, showing the commands used and explaining what they do. It is
highly recommended that you *first* read the general information on
installing (especially the next section of this page) before choosing an
installation scenario that best fits your intended use of
[MoinMoin](http://moinmaster.wikiwikiweb.de/MoinMoin "MoinMaster").

UNIX:

-   [UNIX Installation](/MoinMoin/InstallDocs#unix-install)

Windows:

-   [Windows Installation using
    Apache](/MoinMoin/InstallDocs#win32apache-install)

-   [Windows Installation using
    IIS](/MoinMoin/InstallDocs#win32iis-install)

Mac OS X:

-   [Mac OS X Installation](/MoinMoin/InstallDocs#macosx-install)

Long-Running-Process Setup:

-   [FastCGI Setup using Apache](/MoinMoin/InstallDocs#fastcgi-install)

-   [mod\_python Setup using
    Apache](/MoinMoin/InstallDocs#modpy-install)

-   [Setup using twisted](/MoinMoin/InstallDocs#twisted-install)

------------------------------------------------------------------------

------------------------------------------------------------------------

------------------------------------------------------------------------

------------------------------------------------------------------------

------------------------------------------------------------------------

------------------------------------------------------------------------

------------------------------------------------------------------------

------------------------------------------------------------------------

------------------------------------------------------------------------

------------------------------------------------------------------------

------------------------------------------------------------------------

------------------------------------------------------------------------

------------------------------------------------------------------------

------------------------------------------------------------------------

------------------------------------------------------------------------

------------------------------------------------------------------------
