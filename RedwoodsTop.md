# Overview

The LinGO Redwoods treebank is a collection of hand-annotated corpora
analysed with the \[<http://www.delph-in.net/erg> LinGO ERG\]. For each
utterance from a corpus, the treebank records (in principle) all
analyses hypothesized by the grammar, together with an annotator
decision as to which reading is preferred in context.

The key innovative aspect of the Redwoods approach to treebanking is the
anchoring of all linguistic data captured in the treebank to the HPSG
framework and a generally-available broad-coverage grammar of English,
viz. the \[<http://www.delph-in.net/erg/> LinGO English Resource
Grammar\]. Unlike existing treebanks, there is no need to define a (new)
form of grammatical representation specific to the treebank (and,
consequently, less dissemination effort in establishing this
representation). Instead, the treebank records complete
syntacto-semantic analyses as defined by the LinGO ERG; tools are
provided to extract many different types of linguistic information at
varying granularity.

Other relevant aspects of the Redwoods treebank include the integration
of alternate, though dis-preferred analyses for each utterance and the
dynamic nature of the annotations: as the underlying grammar evolves and
improves its analyses, there is a provision for a (nearly) fully
automated update of the treebank against a version of the original
corpus analysed with the revised grammar. As a methodological results,
part of the Redwoods data are now regularly maintained as part of the
grammar regression cycle with each new release of the ERG.

# Current Development Status

As of January 2005, we have released the
\[<http://redwoods.stanford.edu/ftp/5th/> Fifth Growth\], a
substantially enlarged new revision of the Redwoods treebank. Besides
increased coverage on the existing [VerbMobil](/VerbMobil) data sets
(now including analyses of non-sentential utterances), the Fifth Growth
includes four new data sets drawn from a corpus of ecommerce customer
email (donated to CSLI by a former industrial affiliate).

The following table summarizes Redwoods Fifth Growth in terms of the
total number of utterances, average string length, and average ambiguity
rates for three sub-divisions, viz. rejected items (*t-active = 0*),
fully disambiguated items (*t-active = 1*), and items for which
annotators considered more than one analysis active (*t-active &gt; 1*).
The latter class will typically correspond to multiple analyses that are
either semantically equivalent (as in the two readings of, say, *do you
have time on monday* that correspond to PP attachment to either the main
verb or the auxiliary) or \`pragmatically equivalent' (as in the third
reading of the above example, attaching the PP within the NP complement
of the stative predicate *have*), which is taken to indicate differences
in logical form that are not expected to affect typical NLP
applications. While in earlier Redwoods revisions the partly
disambiguated class was typically considered a last resort measure for
annotators, we expect to make more (and more systematic) use of it in
future revisions. This move is expected to result in a reduction of
ad-hoc disambiguation rules (e.g. a dis-preference for attachment to
auxiliaries or a general low attachment preference), since error
analysis of previous Redwoods revisions suggests that annotators find it
difficult to apply such rules consistently.

-   |           |                 |          |          |                 |         |         |                    |         |         |
    |-----------|:---------------:|:--------:|:--------:|:---------------:|:-------:|:-------:|:------------------:|:-------:|:-------:|
    |           | **tactive = 0** |          |          | **tactive = 1** |         |         | **tactive &gt; 1** |         |         |
    | **VM6**   |       107       |   12.1   |   2448   |      3438       |   7.4   |   239   |         0          |   0.0   |    0    |
    | **VM13**  |       128       |   14.1   |   8562   |      2875       |   7.9   |   407   |         0          |   0.0   |    0    |
    | **VM31**  |       146       |   12.8   |   4465   |      3296       |   5.3   |   235   |         0          |   0.0   |    0    |
    | **VM32**  |       32        |   13.3   |   1637   |       894       |   7.0   |   313   |         0          |   0.0   |    0    |
    | **ECPA**  |       26        |   11.7   |    28    |      1130       |   8.0   |   102   |        275         |   8.8   |   147   |
    | **ECOS**  |       31        |   13.5   |   346    |      1088       |   8.0   |   18    |         24         |  11.6   |   37    |
    | **ECPR**  |       57        |   12.9   |   676    |      1444       |   8.2   |   128   |         0          |   0.0   |    0    |
    | **ECOC**  |       22        |   10.9   |    39    |      1150       |   7.5   |   61    |         0          |   0.0   |    0    |
    | **TREC**  |       22        |   10.9   |    39    |      1150       |   7.5   |   61    |         0          |   0.0   |    0    |
    | **HIKE**  |        1        |   22.0   |   888    |       317       |  12.9   |   216   |         0          |   0.0   |    0    |
    | **Total** |     **572**     | **12.8** | **3697** |    **16782**    | **7.3** | **213** |      **299**       | **9.0** | **138** |

Earlier relevant Redwoods revisions include the
\[<http://redwoods.stanford.edu/ftp/5th/> Second Growth\] and
\[<http://redwoods.stanford.edu/ftp/5th/> Third Growth\].

# Data Format

Unlike in previous Redwoods revisions, the Fifth Growth is distributed
in \[incr tsdb()\] profile form exclusively (see below for instructions
on how to expand the data into a textual export format), and we have
limited the number of dis-preferred analyses per item to a maximum of
the 1,000 *best* analyses according to a simple [MaxEnt](/MaxEnt) model
(derivational features only, no grandparenting) trained on an interim
version of the treebank. In principle, Redwoods users could use the LKB
or PET parsers to obtain the complete set of analyses and then use the
\[incr tsdb()\] update facility to automatically produce a version of
the treebank against the unrestricted profile. However, we expect that
the reduced distribution provides a sufficiently large portion of the
dis-preferred analyses for high-quality stochastic modelling and that
the substantial reduction in overall size will actually benefit
experimentation.

See the [LkbInstallation](LkbInstallation) instructions for details, but
the following should work to obtain a full installation of the LKB, ERG,
\[incr tsdb()\], and Redwoods Fifth Growth data for Linux (x86) and
Solaris (sparc) environments:

      export DELPHINHOME=${HOME}/delphin
      wget http://lingo.stanford.edu/ftp/etc/install
      bash install --redwoods

# Expanding and Exporting

Assuming a functional installation of the LKB, ERG, and \[incr tsdb()\],
the process of exporting all or parts of the Redwoods Fifth Growth data
into a collection of plain text files can be fully automated by virtue
of a shell script provided in the \[incr tsdb()\] data directory. By
default, the script will include the following representations in the
export

-   derivation tree: primary, labeled in terms of grammar-internal
    identifiers;

-   phrase structure tree: derived, labeled using a set of abbreviatory
    symbols;

-   attibute value matrix: derived, the full HPSG sign, including all
    daughters;

-   MRS: derived, in two flavours (raw' and indexed'), meaning
    representation;

-   dependencies: derived, elementary dependency relations (reduced form
    of MRS).

Setting the parameter \*redwoods-export-values\* in the script (see
below) to a sub-set of the above may result in significant savings in
export time and disk space requirements. The default set of (close to
all) export representations requires several cpu days and around 20
gbytes of disk space (as a set of gzip(1)-compressed files) for the full
Redwoods Fifth Growth. Following is an example session to export just
the VM6 section:

      cd $DELPHINHOME/lkb/src/tsdb/home
      ./export redwoods/jun-04/vm6/04-06-11

A full export can be fairly memory-intense for highly ambiguous items,
i.e. it is advisable to run the above in a suitable machine (with, say,
two gbytes of RAM or above). Consult the export script for further
configuration options.

# Bibliography

# Acknowledgements
