# Background

Work in progress: definition of the Grammar Markup Language (GML).

# General Syntax

To not only allow nesting but partially overlapping spans (as we expect
might be seen in HTML or LaTeX sources, for example), there is both an
opening and matching closing tag; both carry their name, e.g

      ⌊i¦text¦i⌋

To not steel 'common' characters, GML utilizes three graphic characters,
the left and right floor symbols and the broken vertical bar. These can
be embedded in GML text, using the following escape conventions

      ⌊⌋⌋
      ⌊⌊⌋
      ⌊¦⌋

These conventions mean that there cannot be empty tags, nor can there be
no content between the opening or closing bracket (⌊ and ⌋) and the
separator (¦).

# List of Element Types

-   headings, at different levels
-   links: do we need different types?
-   lists: numbered and unnumbered; do we need parameters?
-   templates
-   italics
-   bold
-   subscript
-   superscript
-   code
-   math
-   images
-   abbreviations
-   ..
