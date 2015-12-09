Här är en lista över de dedupliceringsregler som används inom SwePub för analys och bibliometri.
## Same URI match
*** Viktning ***
1,01
### Beskrivning
Matchar poster med samma identifierare från MODS-formatet.
### SPARQL-query
[SPARQL-query](https://github.com/libris/swepub-sparql/blob/master/sparqls/Rules/Deduplication/SameURIMatch.sparql)

## Same ISBN match	
### Viktning
–	
### Beskrivning
Regel som konstaterar ISBN-match och genererar triplar om detta. Ger ingen viktning.
### SPARQL-query
[SPARQL-query](https://github.com/libris/swepub-sparql/blob/master/sparqls/Rules/Deduplication/SameISBNMatch.sparql)

## Same Alternative Sub Title match	
### Viktning
Antal tecken i alternativ undertitel, inklusive whitespace, delat med 100. Blir kvoten större än 0,3 returneras 0,3.
### Beskrivning
 Matchar alternativa undertitlar.
### SPARQL-query
[SPARQL-query](https://github.com/libris/swepub-sparql/blob/master/sparqls/Rules/Deduplication/Same%20Alternative%20Sub%20Title%20match.sparql)

## Same Patent Number	
### Viktning
0,9	
### Beskrivning
Matchar på patentnummer.
### SPARQL-query
[SPARQL-query](https://github.com/libris/swepub-sparql/blob/master/sparqls/Rules/Deduplication/Same%20Patent%20Number.sparql)

## Same ISI match	
### Viktning
0,9	
### Beskrivning
Matchar på ISI-Id
### SPARQL-query
[SPARQL-query](https://github.com/libris/swepub-sparql/blob/master/sparqls/Rules/Deduplication/Same%20ISI%20match.sparql)

## Identifiable record tagging	
### Viktning
—	
### Beskrivning
Lägger till tripel om att posten har en identifierare i form av ISBN, ISI-id, DOI, patentnummer, pmid, eller Scopus-id. Ger ingen vikt.
### SPARQL-query
[SPARQL-query](https://github.com/libris/swepub-sparql/blob/master/sparqls/Rules/Deduplication/Identifiable%20record%20tagging.sparql)

## Same Scopus ID match	
### Viktning
0,9	
### Beskrivning
Posterna har identiska Scpous-id:n.
### SPARQL-query
[SPARQL-query](https://github.com/libris/swepub-sparql/blob/master/sparqls/Rules/Deduplication/Same%20Scopus%20ID%20match.sparql)

## Same Alternative Title match	
### Viktning
Antal tecken i alternativ titel, inklusive whitespace, delat med 100. Blir kvoten större än 0,5 returneras  0,5	
### Beskrivning
Posternas 15 första tecknen i alternativtitlarna är identiska.
### SPARQL-query
[SPARQL-query](https://github.com/libris/swepub-sparql/blob/master/sparqls/Rules/Deduplication/Same%20Alternative%20Title%20match.sparql)

## Same PM ID match	
### Viktning
0,9	
### Beskrivning
PM ID överrenstämmer.
### SPARQL-query
[SPARQL-query](https://github.com/libris/swepub-sparql/blob/master/sparqls/Rules/Deduplication/Same%20PM%20ID%20match.sparql)

## Same Sub-Title match	
### Viktning 
Antal tecken i undertitel, inklusive whitespace, delat med 100. Blir kvoten större än 0,5 returneras 0,5	
### Beskrivning
Posternas 15 första tecknen i undertitlarna är identiska.
### SPARQL-query
[SPARQL-query](https://github.com/libris/swepub-sparql/blob/master/sparqls/Rules/Deduplication/Same%20Sub%20Title%20match.sparql)

## Same Title match
### Viktning
Antal tecken i normaliserad titel delat med 100. Blir kvoten större än 0,9 returneras 0,9. BLir kvoten mindre än 0,5 returneras 0,5	
### Beskrivning
De första 15 tecknen i den normaliserade titeln överrensstämmer.
### SPARQL-query
[SPARQL-query](https://github.com/libris/swepub-sparql/blob/master/sparqls/Rules/Deduplication/Same%20Title%20match.sparql)


## Creator Count shortcutting	
### Viktning
–	
### Beskrivning
Lägger till uppgift om antalet upphovsmän i SwePub-ontologin.
### SPARQL-query
[SPARQL-query](https://github.com/libris/swepub-sparql/blob/master/sparqls/Rules/Deduplication/Creator%20Count%20shortcutting.sparql)

## Same DOI match	
### Viktning
–	
### Beskrivning
Konstaterar DOI-matchning.
### SPARQL-query
[SPARQL-query](https://github.com/libris/swepub-sparql/blob/master/sparqls/Rules/Deduplication/Same%20DOI.sparql)

## Same Publication Year match	
### Viktning
0,11	
### Beskrivning
Matchar publiceringsår.
### SPARQL-query
[SPARQL-query](https://github.com/libris/swepub-sparql/blob/master/sparqls/Rules/Deduplication/Same%20Publication%20Year%20match.sparql)


## DOI match weight for non-KON publication type	
### Viktning
0,85	
### Beskrivning
DOI-matchning för icke konferensbidrag.
### SPARQL-query
[SPARQL-query](https://github.com/libris/swepub-sparql/blob/master/sparqls/Rules/Deduplication/DOI%20match%20weight%20for%20non-KON%20publication%20type.sparql)

## Same DOI/Scopus/PMID match conflicts with ISI	
### Viktning
-0,9	
### Beskrivning
Ger minuspoäng om DOI, Scopus eller PM id matchar men inte ISI-id.
### SPARQL-query
[SPARQL-query](https://github.com/libris/swepub-sparql/blob/master/sparqls/Rules/Deduplication/Same%20DOI-Scopus-PMID%20match%20conflicts%20with%20ISI.sparql)

## DOI match weight for KON publication type	
### Viktning
0,4	
### Beskrivning
DOI-matchning för konferensbidrag.
### SPARQL-query
[SPARQL-query](https://github.com/libris/swepub-sparql/blob/master/sparqls/Rules/Deduplication/DOI%20match%20weight%20for%20KON%20publication%20type.sparql)



## Same Creator Count	
### Viktning
0,1	
### Beskrivning
Samma antal upphovsmän, men bara om där föreligger någon annan typ av matchning.

### SPARQL-query
[SPARQL-query](https://github.com/libris/swepub-sparql/blob/master/sparqls/Rules/Deduplication/Same%20Creator%20Count.sparql)



## ISBN match weight for BOK publication type	
### Viktning
Se beskrivning
### Beskrivning
ISBN-matchning för poster med SVEP-kategori “bok”.

### SPARQL-query
[SPARQL-query](https://github.com/libris/swepub-sparql/blob/master/sparqls/Rules/Deduplication/ISBN%20match%20weight%20for%20BOK%20publication%20type.sparql)



## ISBN match weight for non-BOK publication type	
### Viktning
0,5 delat med antalet överensstämmande ISBN	
### Beskrivning
ISBN-matchning för poster som inte har SVEP-kategori “bok”.
### SPARQL-query
[SPARQL-query](https://github.com/libris/swepub-sparql/blob/master/sparqls/Rules/Deduplication/DOI%20match%20weight%20for%20non-KON%20publication%20type.sparql)



## Same Author Local ID match	
### Viktning
0,2 delat med antalet författare	
### Beskrivning
Matchning på lokalt användar-id.
### SPARQL-query
[SPARQL-query](https://github.com/libris/swepub-sparql/blob/master/sparqls/Rules/Deduplication/Same%20Author%20Local%20ID%20match.sparql)



## Same ISI/Scopus/PMID match conflicts with DOI	
### Viktning
-0,7	
### Beskrivning 
Posterna matchar på ISI-id, Scopus-id eller PM-id, men inte på DOI.
### SPARQL-query
[SPARQL-query](https://github.com/libris/swepub-sparql/blob/master/sparqls/Rules/Deduplication/Same%20ISI-Scopus-PMID%20match%20conflicts%20with%20DOI.sparql)



## Same Author Name match	
### Viktning
0,15 delat med antalet författare	
### Beskrivning
Samma författarnamn, men också publikationsår, organisation (som levererat posten) och swpa_m:publicationTypeCode plus annan typ av matchning.
### SPARQL-query
[SPARQL-query](https://github.com/libris/swepub-sparql/blob/master/sparqls/Rules/Deduplication/Same%20Author%20Name%20match.sparql)



## Same Publication Channel match	
### Viktning
0,05	
### Beskrivning
Publikationskanalen är densamma.
### SPARQL-query
[SPARQL-query](https://github.com/libris/swepub-sparql/blob/master/sparqls/Rules/Deduplication/Same%20Publication%20Channel%20match.sparql)



## Same start and end page	
### Viktning
0,1	
### Beskrivning
Start- och slutsida överrensstämmer. Förutsätter tidigare matchningar.
### SPARQL-query
[SPARQL-query](https://github.com/libris/swepub-sparql/blob/master/sparqls/Rules/Deduplication/Same%20start%20and%20end%20page.sparql)


## Same RelatedItem match	
### Viktning
0,05	
### Beskrivning
Redan tidigare matchande poster som har samma RelatedItem men som inte är publicerade i listan över publikationskanaler.
### SPARQL-query
[SPARQL-query](https://github.com/libris/swepub-sparql/blob/master/sparqls/Rules/Deduplication/Same%20RelatedItem%20match%20%E2%80%93%20not%20in%20Publication%20Channel.sparql)



## Assert explicitly Match type	
### Viktning
–	
### Beskrivning
Konstaterar att posten matchar någon annan post.
### SPARQL-query
[SPARQL-query](https://github.com/libris/swepub-sparql/blob/master/sparqls/Rules/Deduplication/Assert%20explicitly%20Match%20type.sparql)



## All possibly Same as with matching weight	
### Viktning
–	
### SPARQL-query
[SPARQL-query](https://github.com/libris/swepub-sparql/blob/master/sparqls/Rules/Deduplication/All%20possibly%20Same%20as%20with%20matching%20weight.sparql)



## Mark Records eligible for De-duplication	
### Viktning
–	
### Beskrivning
Märker upp alla poster färdiga för deduplicering. Dessa måste nå upp till datakvalitetsnivå 3.
### SPARQL-query
[SPARQL-query](https://github.com/libris/swepub-sparql/blob/master/sparqls/Rules/Deduplication/Mark%20Records%20eligible%20for%20De-duplication.sparql)



## SamePublicationAs and SameCreativeWork from Blacklist	 
### Viktning
–	
### SPARQL-query
[SPARQL-query](https://github.com/libris/swepub-sparql/blob/master/sparqls/Rules/Deduplication/SamePublicationAs%20from%20Blacklist.sparql)



## SamePublicationAs and Same CreativeWork without relatedItem	 
### Viktning
–	
### SPARQL-query
[SPARQL-query](https://github.com/libris/swepub-sparql/blob/master/sparqls/Rules/Deduplication/SamePublicationAs%20and%20SameCreativeWork%20without%20relatedItem.sparql)



## SamePublicationAs and SameCreativeWork with matching weight and exclude white list	 
### Viktning
–	
### SPARQL-query
[SPARQL-query](https://github.com/libris/swepub-sparql/blob/master/sparqls/Rules/Deduplication/SamePublicationAs%20and%20SameCreativeWork%20with%20matching%20weight.sparql)


## SameCreativeWork based on Channels list	 
### Viktning
–	
## Beskrivnin
### SPARQL-query
[SPARQL-query](https://github.com/libris/swepub-sparql/blob/master/sparqls/Rules/Deduplication/SameCreativeWork%20based%20on%20Channels%20list.sparql)
