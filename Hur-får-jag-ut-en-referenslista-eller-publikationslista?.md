I Swepub söktjänst <http://swepub.kb.se> finns möjligheten att ta ut en referenslista från träfflistan eller i enskilda bibliografiska poster via Skapa referenser.

Uppgifterna som behövs för att skapa referenser finns även i Swepub för analys och bibliometri. Gör så här för att skapa ett dataunderlag till en publikationslista:

* Gå till http://bibliometri.swepub.kb.se. 
* Börja med att göra en utsökning på personnamn (Upphov/namn) eller ORCID.
* Klicka på fliken Avancerad utsökning på formulärsidan.
* Klistra in följande element i sökfrågan under SELECT DISTINCT efter ?_subject:

````
?_issn
?_isbn
?_publisher
?_place
?_volume
?_issue
?_startPage
?_endPage
````
* Ersätt sedan  ````OPTIONAL { ?Mods swpa_m:titleValueRelatedItem ?_channel }````
med följande element:
````
#START<?_isbn>
OPTIONAL
{ 
?Mods mods_m:hasIdentifier ?ISBN .
?ISBN mods_m:isbnValue ?_isbn .
} 
#END<?_isbn>

#START<?_channel>
OPTIONAL { ?Mods swpa_m:titleValueRelatedItem ?_channel }
#END<?channel>
#START<?issn>
OPTIONAL { ?Mods swpa_m:issnRelatedItem ?_issn }
#END<?_issn>

?Mods a mods_m:Mods .
?Mods mods_m:hasRelatedItem ?RelatedItem .
?RelatedItem mods_m:hasPart ?Part .

#Publisher

?Mods mods_m:hasOriginInfo ?OriginInfo .
OPTIONAL
{
?OriginInfo mods_m:hasPublisher ?Publisher .
?Publisher mods_m:publisherValue ?_publisher .
}
#Place
OPTIONAL
{
?OriginInfo mods_m:hasPlace ?Place .
?Place mods_m:hasPlaceTerm ?PlaceTerm .
?PlaceTerm mods_m:placeTermValue ?_place .
}

#Sidor
OPTIONAL
{
?Part mods_m:hasExtent ?Extent .
?Extent mods_m:hasStart ?StartP .
?StartP a mods_m:Start .
?StartP mods_m:startValue ?_startPage .
?Extent mods_m:hasEnd ?EndP .
?EndP a mods_m:End .
?EndP mods_m:endValue ?_endPage.
}
#Volume
OPTIONAL
{
?Part mods_m:hasDetail ?Detail1 .
?Detail1 mods_m:hasNumber ?Number1 .
?Number1 mods_m:numberValue ?_volume .
?Detail1 mods_m:type "volume"^^xsd:string .
}

#Issue
OPTIONAL
{
?Part mods_m:hasDetail ?Detail2 .
?Detail2 mods_m:hasNumber ?Number2 .
?Number2 mods_m:numberValue ?_issue .
?Detail2 mods_m:type "issue"^^xsd:string .
}
````
* Efter ````OPTIONAL { ?Mods swpa_m:oaType ?_OA }```` lägg till:  
````
?Mods modsm:hasName ?Name . 
#START<?name>
?Name foaf:name ?_name .
#END<?_name>
````

* Klicka på Visa.

Via förhandsgranskningen på formulärsidan kan du kontrollera att du fick med alla viktiga fält till referenslistan. Kom ihåg att förhandsgranskningen endast visar de hundra första raderna av resultatet.

* Exportera filen för att bearbeta dina referenser vidare i ett valfritt referenshanteringsprogram.