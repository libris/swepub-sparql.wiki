Det finns många sätt att hantera detta på. Swepub-projektet använder idag två:

#### Lokalt datalager
Den första lösningen bygger på att man ser query-resultatet som en grund för ett lokalt datalager och flyttar över resultatet till tabeller i en lokal relationsdatabas. 

#### Serialisera query-resultatet
När Swepub internt serialiserar data för vidare indexering i Elasticsearch använder vi ett bibliotek som tar ett resultat i Turtle-format, letar reda på vilka tripplar som hör till samma subjekt och slår ihop dessa till en "post" i JSON-LD-format.
TODO: Lägg in exempel i repot hur man gör. Se katalogen serialization i detta Github-repo.


