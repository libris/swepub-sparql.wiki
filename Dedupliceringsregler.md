Här listas alla dedupliceringsregler. 

## Same URI match
### Viktning
1,01
### Beskrivning
Matchar poster med samma identifierare från MODS-formatet.
[SPARQL-query](https://github.com/libris/swepub-sparql/blob/master/sparqls/Abstract%20Languages)
[SPARQL-query]()

## Same ISBN match	
### Viktning
–	
### Beskrivning
Regel som konstaterar ISBN-match och genererar triplar om detta. Ger ingen viktning.
[SPARQL-query]()

## Same Alternative Sub Title match	
### Viktning
Antal tecken i alternativ undertitel, inklusive whitespace, delat med 100. Blir kvoten större än 0,3 returneras 0,3.
### Beskrivning
 Matchar alternativa undertitlar.
[SPARQL-query]()

## Same Patent Number	
### Viktning
0,9	
### Beskrivning
Matchar på patentnummer.
[SPARQL-query]()

## Same ISI match	
### Viktning
0,9	
### Beskrivning
Matchar på ISI-Id
[SPARQL-query]()

## Identifiable record tagging	
### Viktning
—	
### Beskrivning
Lägger till tripel om att posten har en identifierare i form av ISBN, ISI-id, DOI, patentnummer, pmid, eller Scopus-id. Ger ingen vikt.
[SPARQL-query]()

## Same Scopus ID match	
### Viktning
0,9	
### Beskrivning
Posterna har identiska Scpous-id:n.
[SPARQL-query]()

## Same Alternative Title match	
### Viktning
Antal tecken i alternativ titel, inklusive whitespace, delat med 100. Blir kvoten större än 0,5 returneras  0,5	
### Beskrivning
Posternas 15 första tecknen i alternativtitlarna är identiska.
[SPARQL-query]()

## Same PM ID match	
### Viktning
0,9	
### Beskrivning
PM ID överrenstämmer.
[SPARQL-query]()

## Same Sub-Title match	
### Viktning 
Antal tecken i undertitel, inklusive whitespace, delat med 100. Blir kvoten större än 0,5 returneras 0,5	
### Beskrivning
Posternas 15 första tecknen i undertitlarna är identiska.
[SPARQL-query]()

## Same Title match
### Viktning
Antal tecken i normaliserad titel delat med 100. Blir kvoten större än 0,9 returneras 0,9. BLir kvoten mindre än 0,5 returneras 0,5	
### Beskrivning
De första 15 tecknen i den normaliserade titeln överrensstämmer.
[SPARQL-query]()


## Creator Count shortcutting	
### Viktning
–	
### Beskrivning
Lägger till uppgift om antalet upphovsmän i SwePub-ontologin.
[SPARQL-query]()

## Same DOI match	
### Viktning
–	
### Beskrivning
Konstaterar DOI-matchning.
[SPARQL-query]()

## Same Publication Year match	
### Viktning
0,11	
### Beskrivning
Matchar publiceringsår.
[SPARQL-query]()


## DOI match weight for non-KON publication type	
### Viktning
0,85	
### Beskrivning
DOI-matchning för icke konferensbidrag.
[SPARQL-query]()

## Same DOI/Scopus/PMID match conflicts with ISI	
### Viktning
-0,9	
### Beskrivning
Ger minuspoäng om DOI, Scopus eller PM id matchar men inte ISI-id.
[SPARQL-query]()

## DOI match weight for KON publication type	
### Viktning
0,4	
### Beskrivning
DOI-matchning för konferensbidrag.
### SPARQL-query
[SPARQL-query]()



## Same Creator Count	
### Viktning
0,1	
### Beskrivning
Samma antal upphovsmän, men bara om där föreligger någon annan typ av matchning.
### SPARQL-query
[SPARQL-query]()



## ISBN match weight for BOK publication type	
### Viktning
Se beskrivning
### Beskrivning
ISBN-matchning för poster med SVEP-kategori “bok”.
### SPARQL-query
[SPARQL-query]()



## ISBN match weight for non-BOK publication type	
### Viktning
0,5 delat med antalet överensstämmande ISBN	
### Beskrivning
ISBN-matchning för poster som inte har SVEP-kategori “bok”.
### SPARQL-query
[SPARQL-query]()



## Same Author Local ID match	
### Viktning
0,2 delat med antalet författare	
### Beskrivning
Matchning på lokalt användar-id.
### SPARQL-query
[SPARQL-query]()



## Same ISI/Scopus/PMID match conflicts with DOI	
### Viktning
-0,7	
### Beskrivning 
Posterna matchar på ISI-id, Scopus-id eller PM-id, men inte på DOI.
### SPARQL-query
[SPARQL-query]()



## Same Author Name match	
### Viktning
0,15 delat med antalet författare	
### Beskrivning
Samma författarnamn, men också publikationsår, organisation (som levererat posten) och swpa_m:publicationTypeCode plus annan typ av matchning.
### SPARQL-query
[SPARQL-query]()



## Same Publication Channel match	
### Viktning
0,05	
### Beskrivning
Publikationskanalen är densamma.
### SPARQL-query
[SPARQL-query]()



## Same start and end page	
### Viktning
0,1	
### Beskrivning
Start- och slutsida överrensstämmer. Förutsätter tidigare matchningar.
### SPARQL-query
[SPARQL-query]()


## Same RelatedItem match	
### Viktning
0,05	
### Beskrivning
Redan tidigare matchande poster som har samma RelatedItem men som inte är publicerade i listan över publikationskanaler.
### SPARQL-query
[SPARQL-query]()



## Assert explicitly Match type	
### Viktning
–	
### Beskrivning
Konstaterar att posten matchar någon annan post.
### SPARQL-query
[SPARQL-query]()



## All possibly Same as with matching weight	
### Viktning
–	
### SPARQL-query
[SPARQL-query]()



## Mark Records eligible for De-duplication	
### Viktning
–	
### Beskrivning
Märker upp alla poster färdiga för deduplicering. Dessa måste nå upp till datakvalitetsnivå 3.
### SPARQL-query
[SPARQL-query]()



## SamePublicationAs and SameCreativeWork from Blacklist	 
### Viktning
–	
### SPARQL-query
[SPARQL-query]()



## SamePublicationAs and SameCreativeWork without relatedItem	 
### Viktning
–	
### SPARQL-query
[SPARQL-query]()



## SamePublicationAs and SameCreativeWork with matching weight and exclude white list	 
### Viktning
–	
### SPARQL-query
[SPARQL-query]()


## SameCreativeWork based on Channels list	 
### Viktning
–	
## Beskrivnin
### SPARQL-query
[SPARQL-query]()
