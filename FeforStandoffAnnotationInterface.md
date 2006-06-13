# Time

1130 to 1200 Weds 14th.

# Topics

Interface between standoff XML interface (SMAF) and the deep parser
(deep grammar running on LKB/PET).

Sketch:

\* We need a standard for the process (x) below:

PREPROCESSING --.--&gt; SMAF XML <span class="strike">x</span>&gt; deep
parser

\* Current SMAF looks something like:

{{{&lt;?xml version='1.0' encoding='UTF-8'?&gt;

-   &lt;!DOCTYPE smaf SYSTEM 'smaf.dtd'&gt; &lt;smaf
    addressing='char'&gt;

    -   &lt;olac:olac
        xmlns:olac='<http://www.language-archives.org/OLAC/1.0/>'
        xmlns='<http://purl.org/dc/elements/1.1/>'
        xmlns:xsi='<http://www.w3.org/2001/XMLSchema-instance>'
        xsi:schemaLocation='<http://www.language-archives.org/OLAC/1.0/>
        <http://www.language-archives.org/OLAC/1.0/olac.xsd'%3E>

        -   &lt;dc:identifier&gt;s1&lt;/dc:identifier&gt;
            &lt;creator&gt;x-preprocessor 1.00&lt;/creator&gt;
            &lt;created&gt;16:18:08 6/07/2006 (UTC)&lt;/created&gt;

        &lt;/olac:olac&gt; &lt;fsm init='v0' final='v3'&gt;

        -   &lt;edge type='token' id='t1' from='0' to='3' value='some'
            source='v0' target='v1'/&gt; &lt;edge type='oscar' id='o4'
            from='4' to='13' source='v1' target='v2'&gt;

            -   &lt;fs&gt;

                -   &lt;f name='type'&gt;compound&lt;/f&gt; &lt;f
                    name='surface'&gt;choc&lt;/f&gt;

                &lt;/fs&gt;

            &lt;/edge&gt; &lt;edge type='token' id='t2' from='4' to='13'
            value='chocolate' source='v1' target='v2'/&gt; &lt;edge
            type='token' id='t3' from='14' to='19' value='melts'
            source='v2' target='v3'/&gt;

        &lt;/fsm&gt;

    &lt;/smaf&gt;}}}

\* \[[SciBorg](/SciBorg)\] We have been playing with the use of a config
file to define the mapping (x). This looks something like:

    ;;;; PROCESSOR settings (LKB) (but same for PET?)

    ;; "instantiate chart" with edges of following form:
    ;; token edges (edgeType='tok'), possess: a string (tokenStr)
    ;; non-token edges (edgeType='morph'), may possess: stem + partialTree
    ;; non-token edges which also give rise to token edge in chart (edgeType='tok+morph'):
    ;;    union of 'tok' and 'morph' above

    token.[] -> edgeType='tok' tokenStr=content
    morph.[] -> edgeType='morph' stem=content.stem partialTree=content.partial-tree
    pos.[] -> edgeType='morph'
    oscar.[] -> edgeType='tok+morph' tokenStr=content.surface

    ;;;; GRAMMAR specific settings (ERG)

    ;; map SMAF type into type in grammar's type hierarchy
    ;; map SMAF RMRS content into lexical entry

    oscar.[] -> gRmrs=content.rmrs
    oscar.[type='compound'] -> gType='n_proper_nale'
    oscar.[type='substance'] -> gType='n_proper_nale'
    oscar.[type='element'] -> gType='n_proper_nale'
    oscar.[type='namender'] -> gType='n_proper_nale'

    oscar.[type='adjective'] -> gType='adj_intrans_nale'

\* Collect and examine some examples...
