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
\[\#installscenarios Installation Scenarios\] that help you to
understand how to apply the instructions in different environments.

\[\#basic-install Basic Installation\] explains the "setup.py" step of
the installation in more detail. This applies equally to all scenarios,
and you should read it before trying a live installation.

\[\#trouble-shooting Trouble-shooting\] helps with fixing any general
problems you might encounter, which apply to any installation platform.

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

[Anchor(installscenarios)](/Anchor%28installscenarios%29)

### Sample Installation Scenarios

The following links lead you to concrete examples of installation
sessions, showing the commands used and explaining what they do. It is
highly recommended that you *first* read the general information on
installing (especially the next section of this page) before choosing an
installation scenario that best fits your intended use of
[MoinMoin](http://moinmaster.wikiwikiweb.de/MoinMoin "MoinMaster").

UNIX:

-   \[\#unix-install UNIX Installation\]

Windows:

-   \[\#win32apache-install Windows Installation using Apache\]
-   \[\#win32iis-install Windows Installation using IIS\]

Mac OS X:

-   \[\#macosx-install Mac OS X Installation\]

Long-Running-Process Setup:

-   \[\#fastcgi-install FastCGI Setup using Apache\]
-   \[\#modpy-install mod\_python Setup using Apache\]
-   \[\#twisted-install Setup using twisted\]

[Anchor(basic-install)](/Anchor%28basic-install%29)
[Include(HelpOnInstalling/BasicInstallation)](/Include%28HelpOnInstalling/BasicInstallation%29)

------------------------------------------------------------------------

[Anchor(trouble-shooting)](/Anchor%28trouble-shooting%29)

------------------------------------------------------------------------

[Include(HelpOnInstalling/TroubleShooting, "Trouble-shooting",
1)](/Include%28HelpOnInstalling/TroubleShooting%2C%20%22Trouble-shooting%22%2C%201%29)

------------------------------------------------------------------------

[Anchor(unix-install)](/Anchor%28unix-install%29)

------------------------------------------------------------------------

[Include(HelpOnInstalling/ApacheOnUnix, "UNIX Installation",
1)](/Include%28HelpOnInstalling/ApacheOnUnix%2C%20%22UNIX%20Installation%22%2C%201%29)

------------------------------------------------------------------------

[Anchor(win32apache-install)](/Anchor%28win32apache-install%29)

------------------------------------------------------------------------

[Include(HelpOnInstalling/ApacheOnWin32, "Windows Installation using
Apache",
1)](/Include%28HelpOnInstalling/ApacheOnWin32%2C%20%22Windows%20Installation%20using%20Apache%22%2C%201%29)

------------------------------------------------------------------------

[Anchor(win32iis-install)](/Anchor%28win32iis-install%29)

------------------------------------------------------------------------

[Include(HelpOnInstalling/InternetInformationServer, "Windows
Installation using IIS",
1)](/Include%28HelpOnInstalling/InternetInformationServer%2C%20%22Windows%20Installation%20using%20IIS%22%2C%201%29)

------------------------------------------------------------------------

[Anchor(macosx-install)](/Anchor%28macosx-install%29)

------------------------------------------------------------------------

[Include(HelpOnInstalling/ApacheOnMacOsx, "Mac OS X Installation using
Apache",
1)](/Include%28HelpOnInstalling/ApacheOnMacOsx%2C%20%22Mac%20OS%20X%20Installation%20using%20Apache%22%2C%201%29)

------------------------------------------------------------------------

[Anchor(fastcgi-install)](/Anchor%28fastcgi-install%29)

------------------------------------------------------------------------

[Include(HelpOnInstalling/ApacheWithFastCgi, "FastCGI Setup using
Apache",
1)](/Include%28HelpOnInstalling/ApacheWithFastCgi%2C%20%22FastCGI%20Setup%20using%20Apache%22%2C%201%29)

------------------------------------------------------------------------

[Anchor(modpy-install)](/Anchor%28modpy-install%29)

------------------------------------------------------------------------

[Include(HelpOnInstalling/ApacheWithModPython, "mod\_python Setup using
Apache",
1)](/Include%28HelpOnInstalling/ApacheWithModPython%2C%20%22mod_python%20Setup%20using%20Apache%22%2C%201%29)

------------------------------------------------------------------------

[Anchor(twisted-install)](/Anchor%28twisted-install%29)

------------------------------------------------------------------------

[Include(HelpOnInstalling/TwistedWeb, "Setup using Twisted",
1)](/Include%28HelpOnInstalling/TwistedWeb%2C%20%22Setup%20using%20Twisted%22%2C%201%29)
