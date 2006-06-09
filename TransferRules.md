This page describes the transfer rules used for, among other things,
\[wiki:[MachineTranslationTop](MachineTranslationTop) MT\] and
\[wiki:[JacyGeneration](JacyGeneration) Generation\].

# Transfer Rules

# Interlingua

In MT, if you choose predicate names and definitions wisely, you can
transfer some things without the need for rules. To do this, you list
the predicates in **\*transfer-interlingua-predicates\***.

-   In lkb/mt.lisp:

<!-- -->

    (defparameter *transfer-interlingua-predicates*
      '(lkb::named_rel lkb::proposition_m_rel))
