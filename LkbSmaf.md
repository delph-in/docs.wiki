THIS PAGE IS UNDER CONSTRUCTION

Sample SMAF:

{{{&lt;?xml version='1.0' encoding='UTF-8'?&gt;

-   &lt;!DOCTYPE smaf SYSTEM 'smaf.dtd'&gt; &lt;!-- "SMAF" BRAINSTORMING
    --&gt; &lt;smaf document='URL'&gt;

    -   &lt;text&gt;OPTIONAL INLINE TEXT&lt;/text&gt; &lt;olac:olac
        xmlns:olac='<http://www.language-archives.org/OLAC/1.0/>'
        xmlns='<http://purl.org/dc/elements/1.1/>'
        xmlns:xsi='<http://www.w3.org/2001/XMLSchema-instance>'
        xsi:schemaLocation='<http://www.language-archives.org/OLAC/1.0/>
        <http://www.language-archives.org/OLAC/1.0/olac.xsd'%3E>

        -   &lt;creator&gt;CREATOR&lt;/creator&gt;
            &lt;created&gt;TIMESTAMP&lt;/created&gt; &lt;id&gt;HOG-LIKE
            ID&lt;/id&gt; &lt;!-- more OLAC metadata possible --&gt;

        &lt;/olac:olac&gt; &lt;lattice init='v0' final='v89' cfrom='0'
        cto='100'&gt;

        -   &lt;!-- some simple tokens--&gt; &lt;edge type='token'
            id='t1' cfrom='0' cto='6' source='v0'
            target='v1'&gt;Andrew&lt;/edge&gt; &lt;edge type='token'
            id='t2' cfrom='7' cto='13' source='v0'
            target='v1'&gt;smiles&lt;/edge&gt;

            &lt;!-- part-of-speech --&gt; &lt;edge type='pos' id='p1'
            deps='t1' source='v0' target='v1'&gt;

            -   &lt;meta name='weight'&gt;0.5&lt;/meta&gt; &lt;slot
                name='tagset'&gt;CLAWS&lt;/slot&gt; &lt;f
                name='tag'&gt;NNP&lt;/f&gt;

&lt;!-- for grammar... &lt;f name='type'&gt;$a\_noun\_type&lt;/f&gt;
--&gt;

-   &lt;/edge&gt;

    &lt;!-- sample named entity --&gt; &lt;edge type='namedEntity'
    id='n1' cfrom='10' cto='20' source='v0' target='v1'&gt;

    -   &lt;meta&gt;

        -   &lt;f name='weight'&gt;0.567&lt;/f&gt;

&lt;!-- for grammar... &lt;f name='type'&gt;$generic\_timespan&lt;/f&gt;
--&gt;

-   &lt;f name='surface'&gt;1987 to 1997&lt;/f&gt;

<!-- -->

-   &lt;/meta&gt; &lt;fs type='timespan'&gt;

    -   &lt;f name='from'&gt;

        -   &lt;fs type='point'&gt;

            -   &lt;f name='year'&gt;

                -   &lt;fs type='1987'/&gt;

                &lt;/f&gt;

            &lt;/fs&gt;

        &lt;/f&gt; &lt;f name='to'&gt;

        -   &lt;fs type='point'&gt;

            -   &lt;f name='year'&gt;

                -   &lt;fs type='1997'/&gt;

                &lt;/f&gt;

            &lt;/fs&gt;

        &lt;/f&gt;

    <!-- -->

    -   &lt;/fs&gt; &lt;!-- OR: can we use RMRS in place of above FS?
        --&gt;

<!-- -->

-   &lt;/edge&gt;

    &lt;!-- ... --&gt;

<!-- -->

-   &lt;/lattice&gt;

<!-- -->

-   &lt;/smaf&gt;}}}
