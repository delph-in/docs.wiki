# Objective

scripts for automating parsing, translation, and generation within the
Delphin HPSG framework

Original Author: Eric Nichols &lt;<eric-n@is.naist.jp>&gt; Nara
Institute of Science and Technology

## Installation

\* Via mercurial
$ hg pull 'http://cl.naist.jp/\~eric-n/hg/delphintools' /path/to/delphintools
\* Via tarball

$ wget 'http://cl.naist.jp/\~eric-n/hg/delphintools/archive/tip.tar.gz' -O /path/to/delphintools.tgz
$ cd /path/to/ && tar -zxvf delphintools.tgz

## Shell Environment Setup

Add the following to your .bashrc

    # Batch processing with Delphin
    DTHOME=/path/to/delphintools
    if [ -f $DTHOME/setup.sh ]; then
            . $DTHOME/setup.sh
    fi

## Automation With logon\_do

delphintools/bin/logon\_do provides a simple interface for parsing,
tranlating, and generating using the LOGON binary. It automatically
creates a collection of profiles from a bitext-formatted input file.
