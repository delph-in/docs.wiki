# Background

This page documents a sub-task of the HPC adaptation project at UiO;
please see the [TitanTop](TitanTop) page for background.

For the first few weeks of the project, participants from both groups
will establish a shared knowledge of the relevant DELPH-IN tools,
standard tasks and use patterns, and their interaction with the HPC
environment. This work package will be organized as a series of hands-on
'walk-through' sessions, most likely at a rate of about one half day per
week. The main result of this phase in the project will be a mutual,
in-depth understanding of the available resources, requirements, and
limitations in current software versions. This knowledge will be
documented through a collection of collaboratively authored wiki pags.

Based on the observations made in the initial project phase, VD and user
staff will jointly adapt and 'package' DELPH-IN tools for batch
processing, i.e. prepare a gradual shift of use patterns, away from the
currently predominant interactive style. This work package will create a
standard set of job scripts and configuration mechanisms that automate
common tasks and provide a good balance between ease of use and
flexibility, i.e. user customization of relevant parameters. The
resources developed in this work package will be contributed as new
open-source components to the DELPH-IN repository.

# Parsing

Parsing a corpus (i.e. a sequence of sentences) is an 'embarassingly
parallel' problem, in the sense that processing each sentence is
completely independent of other sentences.
