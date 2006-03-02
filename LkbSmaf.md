THIS PAGE IS UNDER CONSTRUCTION

SMAF is the name we have given to the XML-input format for use with the
DELPH-IN deep processors. A SMAF document describes some segment
(generally, a sentence) of data packaged for input to a deep
processor/parser such as the LKB or PET. (Question: what does SMAF stand
for??? "Sentence MAF", "Silly MAF", "Something-like MAF", "[SoMe](/SoMe)
Annotation Format" ??? My vote goes to "Sentence MAF".)

SMAF is follows the principles of standoff-annotation. This means:

-   the SMAF standoff document exists separately to the "primary data"
    document;
-   standoff pointers (in SMAF, character pointers) link annotations in
    the standoff document to regions (spans) of the "primary data".

Each SMAF document describes a segment of the primary data suitable for
processing by a deep parser -- i.e. this segment should typically
correspond to the notion of sentence. Properties global to a SMAF
document:

-   either document (URL link to primary data) or text (embedded primary
    data, for convenience)... or both (in which case document takes
    precedence)!
-   OLAC-compatible metadata: document identifier, plus optional
    creator,created \[timestamp\],...
-   a global span (cfrom/cto) for this SMAF document
-   a single global lattice, consisting of
    -   specified init(ial) and final nodes
    -   a set of edges, each describing an annotation over the primary
        data

Properties of each edge:

-   an identifier
-   a type (eg. token, pos, named-entity, morphosyntax, ...)
-   a source and a target node
-   \[optional\] a span (defined by character pointers cfrm/cto)
-   \[optional\] deps, a set of edge ids corresponding to edges on which
    the current edge has a dependency

...

SMAF DTD:

    <?xml version="1.0" encoding="UTF-8"?>

    <!-- DTD for SMAF -->
            
    <!ELEMENT smaf   (text?, olac:olac? , lattice ) >
    <!ATTLIST smaf   document CDATA #REQUIRED >

    <!ELEMENT text (#PCDATA) >

    <!ELEMENT lattice   (edge*)>
    <!ATTLIST lattice   init CDATA #IMPLIED
                        final CDATA #IMPLIED
                        cfrom CDATA #IMPLIED
                        cto CDATA #IMPLIED>

    <!ELEMENT edge (slot*, fs*, rmrs*) >
    <!ATTLIST edge id ID #REQUIRED
                   type CDATA #REQUIRED
                   cfrom CDATA #IMPLIED
                   cto CDATA #IMPLIED
                   source CDATA #REQUIRED
                   target CDATA #REQUIRED
                   deps IDREFS #IMPLIED >

    <!ELEMENT slot (#PCDATA) >
    <!ATTLIST slot name CDATA #REQUIRED >

    <!ELEMENT fs (f*) >
    <!ATTLIST fs type CDATA #IMPLIED>
    <!ELEMENT f (#PCDATA|fs)* >
    <!ATTLIST f name CDATA #REQUIRED>

    <!--!ELEMENT olac:olac (dc:creator?,created?,dc:identifier)-->

    <!-- it's too tedious to specify all possible permutations in a DTD, so use ANY instead! -->
    <!ELEMENT olac:olac ANY> 

    <!ATTLIST olac:olac
        xmlns:olac CDATA #FIXED "http://www.language-archives.org/OLAC/1.0/"
        xmlns:dc CDATA #FIXED "http://purl.org/dc/elements/1.1/"
    >

    <!ELEMENT created (#PCDATA)>

    <!--
    THE FOLLOWING IS A TAKEN FROM...

         DTD for the OLAC Metadata Set, version 1.0
         Gary Simons and Steven Bird, 8 April 2003
         
         The definitive definition for an OLAC metadata record is the XML schema
         at:  http://www.language-archives.org/OLAC/1.0/olac.xsd
         
         This DTD is offerred for the convenience of users who need to use DTD-based 
         software.  However, since schemas have more functionality than DTDs, validation
         with this DTD does not guarantee that the document is valid with respect to the schema.

    -->
        
    <!ELEMENT dc:creator (#PCDATA)>
    <!ATTLIST dc:creator
            %attributes;
    >

    <!ELEMENT dc:description (#PCDATA)>
    <!ATTLIST dc:description
            %attributes;
    >

    <!ELEMENT dc:identifier (#PCDATA)>
    <!ATTLIST dc:identifier
            %attributes;
    >
    <!ELEMENT dc:language (#PCDATA)>
    <!ATTLIST dc:language
            %attributes;
    >

Sample SMAF document:

    <?xml version='1.0' encoding='UTF-8'?>
     <!DOCTYPE smaf SYSTEM 'smaf.dtd'>
     <smaf document='URL'>
      <text>OPTIONAL INLINE TEXT</text>
      <olac:olac xmlns:olac='http://www.language-archives.org/OLAC/1.0/' xmlns:dc='http://purl.org/dc/elements/1.1/'>
       <dc:creator>CREATOR</dc:creator>
       <created>TIMESTAMP</created>
       <dc:identifier>HOG-LIKE ID</dc:identifier>
       <!-- more OLAC metadata possible -->
      </olac:olac>
      <lattice init='v0' final='v89' cfrom='0' cto='100'>

       <!-- some simple tokens-->
       <edge type='token' id='t1' cfrom='0' cto='6' source='v0' target='v1'>
        <slot name='surface'>Andrew</slot>
       </edge>
       <edge type='token' id='t2' cfrom='7' cto='13' source='v0' target='v1'>
        <slot name='surface'>smiles</slot>
       </edge>

       <!-- part-of-speech -->
       <edge type='pos' id='p1' deps='t1' source='v0' target='v1'>
         <slot name='weight'>0.5</slot>
         <slot name='tagset'>CLAWS</slot>
         <slot name='tag'>NNP</slot>
    <!-- for grammar...  <f name='type'>$a_noun_type</f> -->
       </edge>

       <!-- sample named entity -->
       <edge type='namedEntity' id='n1' cfrom='10' cto='20' source='v0' target='v1'>
        <slot name='weight'>0.567</slot>
    <!-- for grammar...  <f name='type'>$generic_timespan</f> -->
        <slot name='surface'>1987 to 1997</slot>
        <fs type='timespan'>
           <f name='from'>
              <fs type='point'>
                <f name='year'>
                  <fs type='1987'/>
                </f>
              </fs>
           </f>
           <f name='to'>
              <fs type='point'>
                <f name='year'>
                  <fs type='1997'/>
                </f>
              </fs>
           </f>
         </fs>
         <!-- OR: can we use RMRS in place of above FS? -->
       </edge>

       <!-- ... -->
      </lattice>
     </smaf>
