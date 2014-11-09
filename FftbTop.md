# FFTB: the full forest treebanker

FFTB is a tool for treebanking with DELPH-IN grammars that allows the
selection of an arbitrary tree from the "full forest" without
enumerating/unpacking all analyses in the parsing stage. FFTB is partly
integrated with \[incr tsdb()\] and the LOGON tree; for details on using
FFTB through that toolchain, please see [LogonAnswer](LogonAnswer).

# FFTB on OSX

It is possible to use FFTB independently of the LOGON tree, either on
Linux or on Mac OS X. The instructions below explain how to install and
launch FFTB on OSX. Note that although the treebanking user interface
presented by FFTB will be identical regardless of whether the LOGON tree
is used, some of the ancillary steps, such as preparing a full-forest
profile to use with FFTB, may be quite different when the LOGON tree is
not used. Such methods are experimental and not (yet) discussed here.

-   Download <http://sweaglesw.org/linguistics/osx-fftb.tar.gz>

-   $ cd osx-fftb

-   $ export DYLD\_LIBRARY\_PATH=./dependencies/

-   $ ./fftb -g erg-1214.dat --browser path/to/profile

The adventurous can attempt to compile and run a standalone fftb on
linux from the SVN repository: <http://sweaglesw.org/svn/treebank/trunk>
