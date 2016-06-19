# Revising the algebra

Here are some additional comments which may be useful for the algebra
discussion:

## Existing algebra is broken with intrinsic variable grammars

The algebra as originally defined says that the semantic head provides
the slot and the hook (the index and ltop plus xarg or whatever). This
worked for adjective-noun combination when we didn't use event variables
on adjectives, because the hooks were equated. Once one does this with
event variables on adjectives, the slot is on the adjective but the
INDEX of the adjective-noun combination has to come from the noun, so we
don't have a notion of semantic headedness any more. With scopal
modification (adverbs like \`probably'), the index comes from the
modified verb and the ltop comes from the adverb, hence the hook isn't
transmitted as a whole.

This could perhaps be fixed but points to a deeper issue: when we
originally developed the algebra, we (at least me, and I think Alex)
were influenced by previous approaches to want a notion of functor and
argument, with the functor (aka semantic head) providing the slot and
the hook. This is not tenable without some operation that does something
drastic to the functor. Arguably this is analogous to some of the
type-raising operations in conventional approaches. e.g., in lambda
calculus, one can make an NP into a functor. But we always thought of
this as a problem with those approaches, so this doesn't seem like a
good path to go down.

Another issue is that the connection to the syntax is looser than I
would like. The syntax and semantics cannot be completely isomorphic
(again, this is a divergence from categorial grammars of various types)
but we really would like the relationship to be regular with limited
exceptions.

## Modest proposal
