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

What about self closing tags (for instance images)? The following should
work okay:

      ⌊img⌋?

# List of Element Types

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Name</strong></p></td>
<td><p><strong>GML markup</strong></p></td>
<td><p><strong>Comment</strong></p></td>
<td><p><strong>Mediawiki markup</strong></p></td>
</tr>
<tr class="even">
<td><p>Heading</p></td>
<td><p>⌊=¦text¦=⌋</p></td>
<td><p>level as an attribute or maybe use a html-style tag</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Link</p></td>
<td><p>⌊&gt;¦text¦&gt;⌋</p></td>
<td><p>do we need different types? optional target attribute?</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Template</p></td>
<td><p>⌊x¦text¦template-name¦par1¦par2¦x⌋</p></td>
<td><p>ditch the curly braces? normal or broken vertical bars?</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Source code</p></td>
<td><p>⌊code¦text¦code⌋</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>List</p></td>
<td><p>⌊1¦⌊#¦item1¦#⌋⌊#¦item2¦#⌋¦1⌋ and ⌊•¦⌊#¦foo¦#⌋⌊#¦bar¦#⌋¦•⌋ ?</p></td>
<td><p>numbered and unnumbered; do we need parameters?</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>List item</p></td>
<td><p>⌊#¦item¦#⌋</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Bold</p></td>
<td><p>⌊*¦text¦*⌋</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Italics</p></td>
<td><p>⌊/¦text¦/⌋</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Strike through</p></td>
<td><p>⌊-¦text¦-⌋</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Tele-typed</p></td>
<td><p>⌊t¦text¦t⌋</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Quote</p></td>
<td><p>⌊"¦text¦"⌋</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Abbreviation</p></td>
<td><p>⌊.¦text¦.⌋</p></td>
<td><p>optional parameter for the extended term?</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Underline</p></td>
<td><p>⌊_¦text¦_⌋</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Superscript</p></td>
<td><p>⌊^¦text¦^⌋</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Subscript</p></td>
<td><p>⌊,¦text¦,⌋</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Small text</p></td>
<td><p>⌊↓¦text¦↓⌋ ?</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Big text</p></td>
<td><p>⌊↑¦text¦↑⌋ ?</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Paragraph</p></td>
<td><p>⌊p¦text¦p⌋</p></td>
<td><p>(?)</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Definiton list</p></td>
<td><p>⌊:¦term¦definition¦:⌋(???)</p></td>
<td><p>The term is not obligatory in mediawiki, the definition-description (:) is often used to indent text.</p></td>
<td><p>;term<br />
:definition</p></td>
</tr>
<tr class="odd">
<td><p>Variable</p></td>
<td style="text-align: center;" colspan="2"><p>Merge with source code ?</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Math</p></td>
<td style="text-align: center;" colspan="2"><p>Merge with source code ?</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Citation</p></td>
<td><p>⌊cite¦text¦cite⌋</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Image</p></td>
<td><p>⌊img⌋</p></td>
<td><p>what about captions?</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Preformatted text</p></td>
<td><p>⌊pre¦text¦pre⌋</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Ruby (and friends)</p></td>
<td></td>
<td><p>(?)</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Div</p></td>
<td></td>
<td><p>Merge with Paragraph?</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>span/font/center</p></td>
<td></td>
<td><p>(?)</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Forced line break</p></td>
<td></td>
<td><p>(?)</p></td>
<td></td>
</tr>
</tbody>
</table>

[List of mediawiki markup](http://folk.uio.no/larsjsol/elements.ods)

For tags observed in collected html, see in
[WeSearch/DataCollection](WeSearch_DataCollection) (the only elements I
can see are missing are those related to tables - which won't be
included as they're outside of the scope of linguistic relevance?
([XHTML spec](http://www.w3schools.com/tags/default.asp).)

We might also want to consider the [Text Encoding
Initiative](http://www.tei-c.org/release/doc/tei-p5-doc/en/html/REF-ELEMENTS.html)
-- though that's an awful lot of types!
