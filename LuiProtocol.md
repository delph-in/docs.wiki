# Background

For all we know, LUI talks a variant of the so-called *Linguistic Server
Protocol* (LSP), which was first implemented in the LKB. This page is
intended to document enough of the protocol to make it feasible to
connect LUI to other processing engines.

In the following, we take a LUI-centric perspective, i.e. *incoming*
means commands sent to LUI.

# Data Types

# Incoming Commands

-   quit

-   parameter

-   message

-   group \[ *integer* \] *integer* *string*

-   tree *integer* *tree* *string*

-   chart

-   avm

-   text

-   update *integer*

-   close *integer*

# Outgoing Commands

-   compare *integer*+
