Här listas alla dedupliceringsregler. 

## Same URI match
### Viktning
1,01
### Beskrivning
Matchar poster med samma identifierare från MODS-formatet.
## Same ISBN match	
### Viktning
–	
### Beskrivning
Regel som konstaterar ISBN-match och genererar triplar om detta. Ger ingen viktning.
## Same Alternative Sub Title match	
### Viktning
Se beskrivning
### Beskrivning
Antal tecken i alternativ undertitel, inklusive whitespace, delat med 100. Blir kvoten större än 0,3 returneras 0,3. Matchar alternativa undertitlar.
## Same Patent Number	
### Viktning
0,9	
### Beskrivning
Matchar på patentnummer.
## Same ISI match	
### Viktning
0,9	
### Beskrivning
Matchar på ISI-Id
## Identifiable record tagging	
### Viktning
—	
### Beskrivning
Lägger till tripel om att posten har en identifierare i form av ISBN, ISI-id, DOI, patentnummer, pmid, eller Scopus-id. Ger ingen vikt.
## Same Scopus ID match	
### Viktning
0,9	
### Beskrivning
Posterna har identiska Scpous-id:n.
## Same Alternative Title match	Antal tecken i alternativ titel, inklusive whitespace, delat med 100. Blir kvoten större än 0,5 returneras 
### Viktning
0,5	Posternas 15 första tecknen i alternativtitlarna är identiska.
## Same PM ID match	
### Viktning
0,9	
### Beskrivning
PM ID överrenstämmer.
## Same Sub-Title match	Antal tecken i undertitel, inklusive whitespace, delat med 100. Blir kvoten större än 0,5 returneras 0,5	
### Beskrivning
Posternas 15 första tecknen i undertitlarna är identiska.
## Same Title match	
### Beskrivning
Antal tecken i normaliserad titel delat med 100. Blir kvoten större än 0,9 returneras 0,9. BLir kvoten mindre än 0,5 returneras 0,5	De första 15 tecknen i den normaliserade titeln överrensstämmer.
## Creator Count shortcutting	
### Viktning
–	
### Beskrivning
Lägger till uppgift om antalet upphovsmän i SwePub-ontologin.
## Same DOI match	
### Viktning
–	
### Beskrivning
Konstaterar DOI-matchning.
## Same Publication Year match	
### Viktning
0,11	
### Beskrivning
Matchar publiceringsår.
## DOI match weight for non-KON publication type	
### Viktning
0,85	
### Beskrivning
DOI-matchning för icke konferensbidrag.
same DOI/Scopus/PMID match conflicts with ISI	
### Viktning
-0,9	
### Beskrivning
Ger minuspoäng om DOI, Scopus eller PM id matchar men inte ISI-id.
## DOI match weight for KON publication type	
### Viktning
0,4	
### Beskrivning
DOI-matchning för konferensbidrag.
## Same Creator Count	
### Viktning
0,1	
### Beskrivning
Samma antal upphovsmän, men bara om där föreligger någon annan typ av matchning.
## ISBN match weight for BOK publication type	
### Viktning
Se beskrivning
### Beskrivning
0,8 delat med antalet överrenstämmande ISBN	ISBN-matchning för poster med SVEP-kategori “bok”.
## ISBN match weight for non-BOK publication type	
### Viktning
0,5 delat med antalet överrenstämmande ISBN	
### Beskrivning
ISBN-matchning för poster som inte har SVEP-kategori “bok”.
## Same Author Local ID match	
### Viktning
0,2 delat med antalet författare	
### Beskrivning
Matchning på lokalt användar-id.
## Same ISI/Scopus/PMID match conflicts with DOI	
### Viktning
-0,7	
### Beskrivning 
Posterna matchar på ISI-id, Scopus-id eller PM-id, men inte på DOI.
## Same Author Name match	
### Viktning
0,15 delat med antalet författare	
### Beskrivning
Samma författarnamn, men också publikationsår, organisation (som levererat posten) och swpa_m:publicationTypeCode plus annan typ av matchning.
## Same Publication Channel match	
### Viktning
0,05	
### Beskrivning
Publikationskanalen är densamma.
## Same start and end page	
### Viktning
0,1	
### Beskrivning
Start- och slutsida överrensstämmer. Förutsätter tidigare matchningar.
## Same RelatedItem match	
### Viktning
0,05	
### Beskrivning
Redan tidigare matchande poster som har samma RelatedItem men som inte är publicerade i listan över publikationskanaler.
## Assert explicitly Match type	
### Viktning
–	
### Beskrivning
Konstaterar att posten matchar någon annan post.
## All possibly Same as with matching weight	
### Viktning
–	
## Mark Records eligible for De-duplication	
### Viktning
–	
### Beskrivning
Märker upp alla poster färdiga för deduplicering. Dessa måste nå upp till datakvalitetsnivå 3.
## SamePublicationAs and SameCreativeWork from Blacklist	 
### Viktning
–	
## SamePublicationAs and SameCreativeWork without relatedItem	 
### Viktning
–	
## SamePublicationAs and SameCreativeWork with matching weight and exclude white list	 
### Viktning
–	
## SameCreativeWork based on Channels list	 
### Viktning
–	