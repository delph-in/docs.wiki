**Itsdb** is a hard to pronounce, powerful tool for profiling and
treebanking.

## Treebanking

### Normalizing

When you annotate an item, the old unannotated entry for that item in
the database is not deleted, but rather the database is augmented with
another entry recording the updated information about that item, along
with a version indicator showing that the annoated entry is more recent
than the original one. But this version annotation is not dynamically
queried when you impose conditions, so to make the version information
usable you have to periodically "normalize" the database.

You normalize by selecting Trees:Normalize} and give a name for the new
normalized database (since the old one will not be overwritten). This
step should not be too time-consuming as long as your databases has
fewer than 3000 items in them (recommended). In Hinoki, we find a
database with 2000 items and a maximum of 5,000 results is quite slow,
taking several hours (2005-03-25).

**NOTE:** Remember to set the Options:TSQL Condition to no condition,
otherwise only some trees will be normalized.

#### Thinning Normalizing

This saves only the results for good trees, making a much smaller
profile.

It is possible to save MRSs for the treebanked sentences by setting
(setq tsdb::\*redwoods-semantix-hook\* "mrs::mrs-get-string") .

### Clear Cutting

If you for some reason you wish to delete all the trees (e.g., you made
a false start with the update process for Run 2) you can (verrrrryyyy
carefully) discard the new annotations by selecting Trees:Clear Cut. Be
certain (as in positive) that you are removing these annotations for Run
2, not the hand-coded real annotations you constructed painstakingly for
Run 1, as clear cutting fells all the trees.

## Debugging Aids

### MRS Checking

If your profile has MRSs scored, you can check whether they scope or not
by setting the switch \[Options::result filter::mrs scoping\] and then
browsing the results: \[Browse::Results\]. Helpful diagnostic messages
should be ouptut in the \*common-lisp\* buffer.

Note, if you have too many results stored, then this will be either very
slow, or crash. You should only really do it for profiles with 1 or 2
results per item.
