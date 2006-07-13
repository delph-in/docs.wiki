Here are some note about installing the HoG on different distributions.

== Japanese Configuration ===

### ChaSen

You must have [ChaSen](/ChaSen) installed, and it must use the IPA
dictionaries.

You then configure the path names in {hog/conf/ja/chasen.cfg.

    # path to server binary
    chasen.binary=/usr/bin/chasen
    # path to libraries for server
    chasen.libs=components/chasen/lib

And the dictionary path name in hog/conf/ja/chasenrc-xml:

    (GRAMMAR  /usr/share/chasen/dic/ipadic)

And in hog/components/sprout/Project:

    MorphologyApplicationPath=/usr/bin/chasen

**Note** this is usually the same as chasen.binary.

#### Debian/Ubuntu

How to get [ChaSen](/ChaSen):

    sudo apt-get install chasen ipadic
