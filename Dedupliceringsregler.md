Här listas alla dedupliceringsregler. 

## Same URI match
### Viktning
1,01
### Beskrivning
Matchar poster med samma identifierare från MODS-formatet.
### SPARQL-query
````
# Same URI match
CONSTRUCT
{
?uriMatch a swpa_m:URIIdentityMatch .
?Mods1 swpa_m:hasMatch ?uriMatch .
?uriMatch swpa_m:hasTarget ?Mods2 .
?uriMatch swpa_m:compares ?Identifier1 .
?uriMatch swpa_m:compares ?Identifier2 .
?uriMatch swpa_m:weight “1.01”^^xsd:float .
}
WHERE
{
{
SELECT
bif:sprintf_iri(‘http://swepub.kb.se/SwePubAnalysis/data#URIIdentityMatch__%s’, bif:substring(sql:localName( ?Mods1 ),7,1000)) as ?uriMatch
?Mods1 ?Mods2 ?Identifier1 ?Identifier2
WHERE
{
FILTER( ?Mods1 != ?Mods2 )
?Mods1 mods_m:hasIdentifier ?Identifier1 .
?Mods1 a mods_m:Mods .
?Identifier1 a mods_m:Identifier .
?Identifier1 mods_m:type “uri”^^xsd:string .
?Identifier1 mods_m:identifierValue ?_identifierValue .?Mods2 mods_m:hasIdentifier ?Identifier2 .
?Mods2 a mods_m:Mods .
?Identifier2 a mods_m:Identifier .
?Identifier2 mods_m:type “uri”^^xsd:string .
?Identifier2 mods_m:identifierValue ?_identifierValue .
}
}
}
```
## Same ISBN match	
### Viktning
–	
### Beskrivning
Regel som konstaterar ISBN-match och genererar triplar om detta. Ger ingen viktning.
### SPARQL-query
````
# Same ISBN match
CONSTRUCT
{
?uriMatch a swpa_m:ISBNIdentityMatch .
?Mods1 swpa_m:hasMatch ?uriMatch .
?uriMatch swpa_m:hasTarget ?Mods2 .
?uriMatch swpa_m:compares ?Identifier1 .
?uriMatch swpa_m:compares ?Identifier2 .
}
WHERE
{
{
SELECT DISTINCT
bif:sprintf_iri(‘http://swepub.kb.se/SwePubAnalysis/data#ISBNIdentityMatch__%s’, bif:substring(sql:localName( ?Identifier1),13,1000)) as ?uriMatch
?Mods1 ?Mods2 ?Identifier1 ?Identifier2
WHERE
{
FILTER( ?Mods1 != ?Mods2 )
?Mods1 mods_m:hasIdentifier ?Identifier1 .
?Mods1 a mods_m:Mods .
?Identifier1 a mods_m:Identifier .
?Identifier1 mods_m:isbnHyphens ?isbn .?Mods2 mods_m:hasIdentifier ?Identifier2 .
?Mods2 a mods_m:Mods .
?Identifier2 a mods_m:Identifier .
?Identifier2 mods_m:isbnHyphens ?isbn .
}}
}
```
## Same Alternative Sub Title match	
### Viktning
Antal tecken i alternativ undertitel, inklusive whitespace, delat med 100. Blir kvoten större än 0,3 returneras 0,3.
### Beskrivning
 Matchar alternativa undertitlar.
### SPARQL-query
````
#Same Alternative Sub Title match
CONSTRUCT
{
?uriMatch a swpa_m:AlternativeSubTitleMatch .
?Mods1 swpa_m:hasMatch ?uriMatch .
?uriMatch swpa_m:hasTarget ?Mods2 .
?uriMatch swpa_m:compares ?SubTitle1 .
?uriMatch swpa_m:compares ?SubTitle2 .
?uriMatch swpa_m:weight ?weight
}
WHERE
{
{
SELECT
bif:sprintf_iri(‘http://swepub.kb.se/SwePubAnalysis/data#AlternativeSubTitleMatch__%s’, ?localid) as ?uriMatch
?Mods1 ?Mods2 ?SubTitle1 ?SubTitle2
bif:__min(xsd:float(strlen(?subTitleValue)) / 100.0, 0.3) as ?weightWHERE
{
FILTER( ?Mods1 != ?Mods2 )?Mods1 mods_m:hasTitleInfo ?TitleInfo1 .
?Mods1 a mods_m:Mods .
?Mods1 swpa_m:localID ?localid .
?TitleInfo1 a mods_m:TitleInfo .
?TitleInfo1 mods_m:type ‘alternative’^^xsd:string .
?TitleInfo1 mods_m:hasSubTitle ?SubTitle1 .
?SubTitle1 mods_m:subTitleValueNormalized ?subTitleValue .?Mods2 mods_m:hasTitleInfo ?TitleInfo2 .
?Mods2 a mods_m:Mods .
?TitleInfo2 a mods_m:TitleInfo .
?TitleInfo2 mods_m:type ‘alternative’^^xsd:string .
?TitleInfo2 mods_m:hasSubTitle ?SubTitle2 .
?SubTitle2 mods_m:subTitleValueNormalized ?subTitleValue .FILTER ( strlen( ?subTitleValue) > 15 )
}
}
}
````
## Same Patent Number	
### Viktning
0,9	
### Beskrivning
Matchar på patentnummer.
### SPARQL-query
````
Same Patent Number
CONSTRUCT
{
?uriMatch a swpa_m:PatentNumberMatch .
?Mods1 swpa_m:hasMatch ?uriMatch .
?uriMatch swpa_m:hasTarget ?Mods2 .
?uriMatch swpa_m:compares ?Identifier1 .
?uriMatch swpa_m:compares ?Identifier2 .
?uriMatch swpa_m:weight “0.9”^^xsd:float .
}
WHERE
{
{
SELECT
bif:sprintf_iri(‘http://swepub.kb.se/SwePubAnalysis/data#PatentNumberMatch__%s’, bif:substring(sql:localName( ?Mods1 ),7,1000)) as ?uriMatch
?Mods1 ?Mods2 ?Identifier1 ?Identifier2 ?pn
WHERE
{
FILTER( ?Mods1 != ?Mods2 )
?Mods1 mods_m:hasIdentifier ?Identifier1 .
?Mods1 a mods_m:Mods .
?Identifier1 a mods_m:Identifier .
?Identifier1 mods_m:type “patent_number”^^xsd:string .
?Identifier1 mods_m:identifierValue ?pn .?Mods2 mods_m:hasIdentifier ?Identifier2 .
?Mods2 a mods_m:Mods .
?Identifier2 a mods_m:Identifier .
?Identifier2 mods_m:type “patent_number”^^xsd:string .
?Identifier2 mods_m:identifierValue ?pn .
}
}
FILTER ( bif:length(?pn) > 10)
}
````
## Same ISI match	
### Viktning
0,9	
### Beskrivning
Matchar på ISI-Id
### SPARQL-query
````
# Same ISI match
CONSTRUCT
{
?uriMatch a swpa_m:ISIIdentityMatch .
?Mods1 swpa_m:hasMatch ?uriMatch .
?uriMatch swpa_m:hasTarget ?Mods2 .
?uriMatch swpa_m:compares ?Identifier1 .
?uriMatch swpa_m:compares ?Identifier2 .
?uriMatch swpa_m:weight “0.9”^^xsd:float .
}
WHERE
{
{
SELECT
bif:sprintf_iri(‘http://swepub.kb.se/SwePubAnalysis/data#ISIIdentityMatch__%s’, bif:substring(sql:localName( ?Mods1 ),7,1000)) as ?uriMatch
?Mods1 ?Mods2 ?Identifier1 ?Identifier2
WHERE
{
FILTER( ?Mods1 != ?Mods2 )
?Mods1 mods_m:hasIdentifier ?Identifier1 .
?Mods1 a mods_m:Mods .
?Identifier1 a mods_m:Identifier .
?Identifier1 mods_m:isiValue ?isi .?Mods2 mods_m:hasIdentifier ?Identifier2 .
?Mods2 a mods_m:Mods .
?Identifier2 a mods_m:Identifier .
?Identifier2 mods_m:isiValue ?isi .
}
}
}
````
## Identifiable record tagging	
### Viktning
—	
### Beskrivning
Lägger till tripel om att posten har en identifierare i form av ISBN, ISI-id, DOI, patentnummer, pmid, eller Scopus-id. Ger ingen vikt.
### SPARQL-query
````
# Identifiable record tagging
CONSTRUCT
{
?Mods a swpa_m:IdentifiableRecord.
}
WHERE
{
?Mods a mods_m:Mods .
?Mods mods_m:hasIdentifier ?Identifier .
?Identifier a mods_m:Identifier .
?Identifier mods_m:type ?_type .
FILTER(?_type IN ( “doi”^^xsd:string, “isbn”^^xsd:string, “isi”^^xsd:string, “patent_number”^^xsd:string, “pmid”^^xsd:string, “scopus”^^xsd:string ))
}
````
## Same Scopus ID match	
### Viktning
0,9	
### Beskrivning
Posterna har identiska Scpous-id:n.
### SPARQL-query
````
# Same Scopus ID match
CONSTRUCT
{
?uriMatch a swpa_m:ScopusIdentityMatch .
?Mods1 swpa_m:hasMatch ?uriMatch .
?uriMatch swpa_m:hasTarget ?Mods2 .
?uriMatch swpa_m:compares ?Identifier1 .
?uriMatch swpa_m:compares ?Identifier2 .
?uriMatch swpa_m:weight “0.9”^^xsd:float .
}
WHERE
{
{
SELECT
bif:sprintf_iri(‘http://swepub.kb.se/SwePubAnalysis/data#ScopusIdentityMatch__%s’, bif:substring(sql:localName( ?Mods1 ),7,1000)) as ?uriMatch
?Mods1 ?Mods2 ?Identifier1 ?Identifier2
WHERE
{
FILTER( ?Mods1 != ?Mods2 )
?Mods1 mods_m:hasIdentifier ?Identifier1 .
?Mods1 a mods_m:Mods .
?Identifier1 a mods_m:Identifier .
?Identifier1 mods_m:scopusValue ?scopusid .?Mods2 mods_m:hasIdentifier ?Identifier2 .
?Identifier2 a mods_m:Identifier .
?Identifier2 mods_m:scopusValue ?scopusid .
}
}
}
````
## Same Alternative Title match	
### Viktning
Antal tecken i alternativ titel, inklusive whitespace, delat med 100. Blir kvoten större än 0,5 returneras  0,5	
### Beskrivning
Posternas 15 första tecknen i alternativtitlarna är identiska.
### SPARQL-query
````
# Same Alternative Title match
CONSTRUCT
{
?uriMatch a swpa_m:AlternativeTitleMatch .
?Mods1 swpa_m:hasMatch ?uriMatch .
?uriMatch swpa_m:hasTarget ?Mods2 .
?uriMatch swpa_m:compares ?Title1 .
?uriMatch swpa_m:compares ?Title2 .
?uriMatch swpa_m:weight ?weight
}
WHERE
{
{
SELECT
bif:sprintf_iri(‘http://swepub.kb.se/SwePubAnalysis/data#AlternativeTitleMatch__%s’, ?localid) as ?uriMatch
?Mods1 ?Mods2 ?Title1 ?Title2
bif:__min(xsd:float(strlen(?titlevalue)) / 100.0, 0.5) as ?weightWHERE
{
FILTER( ?Mods1 != ?Mods2 )?Mods1 mods_m:hasTitleInfo ?TitleInfo1 .
?Mods1 a mods_m:Mods .
?Mods1 swpa_m:localID ?localid .
?TitleInfo1 a mods_m:TitleInfo .
?TitleInfo1 mods_m:type ‘alternative’^^xsd:string .
?TitleInfo1 mods_m:hasTitle ?Title1 .
?Title1 mods_m:titleValueNormalized ?titlevalue .?Mods2 mods_m:hasTitleInfo ?TitleInfo2 .
?Mods2 a mods_m:Mods .
?TitleInfo2 a mods_m:TitleInfo .
?TitleInfo2 mods_m:type ‘alternative’^^xsd:string .
?TitleInfo2 mods_m:hasTitle ?Title2 .
?Title2 mods_m:titleValueNormalized ?titlevalue .FILTER ( strlen( ?titlevalue) > 15 )
}
}
}
````
## Same PM ID match	
### Viktning
0,9	
### Beskrivning
PM ID överrenstämmer.
### SPARQL-query
````
````
## Same Sub-Title match	
### Viktning 
Antal tecken i undertitel, inklusive whitespace, delat med 100. Blir kvoten större än 0,5 returneras 0,5	
### Beskrivning
Posternas 15 första tecknen i undertitlarna är identiska.
### SPARQL-query
````
````
## Same Title match
### Viktning
Antal tecken i normaliserad titel delat med 100. Blir kvoten större än 0,9 returneras 0,9. BLir kvoten mindre än 0,5 returneras 0,5	
### Beskrivning
De första 15 tecknen i den normaliserade titeln överrensstämmer.
### SPARQL-query
````
````

## Creator Count shortcutting	
### Viktning
–	
### Beskrivning
Lägger till uppgift om antalet upphovsmän i SwePub-ontologin.
### SPARQL-query
````
````

## Same DOI match	
### Viktning
–	
### Beskrivning
Konstaterar DOI-matchning.
### SPARQL-query
````
````

## Same Publication Year match	
### Viktning
0,11	
### Beskrivning
Matchar publiceringsår.
### SPARQL-query
````
````

## DOI match weight for non-KON publication type	
### Viktning
0,85	
### Beskrivning
DOI-matchning för icke konferensbidrag.
## Same DOI/Scopus/PMID match conflicts with ISI	
### Viktning
-0,9	
### Beskrivning
Ger minuspoäng om DOI, Scopus eller PM id matchar men inte ISI-id.
### SPARQL-query
````
````
## DOI match weight for KON publication type	
### Viktning
0,4	
### Beskrivning
DOI-matchning för konferensbidrag.
### SPARQL-query
````

````

## Same Creator Count	
### Viktning
0,1	
### Beskrivning
Samma antal upphovsmän, men bara om där föreligger någon annan typ av matchning.
### SPARQL-query
````

````

## ISBN match weight for BOK publication type	
### Viktning
Se beskrivning
### Beskrivning
ISBN-matchning för poster med SVEP-kategori “bok”.
### SPARQL-query
````

````

## ISBN match weight for non-BOK publication type	
### Viktning
0,5 delat med antalet överensstämmande ISBN	
### Beskrivning
ISBN-matchning för poster som inte har SVEP-kategori “bok”.
### SPARQL-query
````

````

## Same Author Local ID match	
### Viktning
0,2 delat med antalet författare	
### Beskrivning
Matchning på lokalt användar-id.
### SPARQL-query
````

````

## Same ISI/Scopus/PMID match conflicts with DOI	
### Viktning
-0,7	
### Beskrivning 
Posterna matchar på ISI-id, Scopus-id eller PM-id, men inte på DOI.
### SPARQL-query
````

````

## Same Author Name match	
### Viktning
0,15 delat med antalet författare	
### Beskrivning
Samma författarnamn, men också publikationsår, organisation (som levererat posten) och swpa_m:publicationTypeCode plus annan typ av matchning.
### SPARQL-query
````

````

## Same Publication Channel match	
### Viktning
0,05	
### Beskrivning
Publikationskanalen är densamma.
### SPARQL-query
````

````

## Same start and end page	
### Viktning
0,1	
### Beskrivning
Start- och slutsida överrensstämmer. Förutsätter tidigare matchningar.
### SPARQL-query
````

````
## Same RelatedItem match	
### Viktning
0,05	
### Beskrivning
Redan tidigare matchande poster som har samma RelatedItem men som inte är publicerade i listan över publikationskanaler.
### SPARQL-query
````

````

## Assert explicitly Match type	
### Viktning
–	
### Beskrivning
Konstaterar att posten matchar någon annan post.
### SPARQL-query
````

````

## All possibly Same as with matching weight	
### Viktning
–	
### SPARQL-query
````

````

## Mark Records eligible for De-duplication	
### Viktning
–	
### Beskrivning
Märker upp alla poster färdiga för deduplicering. Dessa måste nå upp till datakvalitetsnivå 3.
### SPARQL-query
````

````

## SamePublicationAs and SameCreativeWork from Blacklist	 
### Viktning
–	
### SPARQL-query
````

````

## SamePublicationAs and SameCreativeWork without relatedItem	 
### Viktning
–	
### SPARQL-query
````

````

## SamePublicationAs and SameCreativeWork with matching weight and exclude white list	 
### Viktning
–	
### SPARQL-query
````

````
## SameCreativeWork based on Channels list	 
### Viktning
–	
## Beskrivnin
### SPARQL-query
````

````