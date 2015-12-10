Det finns många sätt att hantera detta på. SwePubprojektet använder idag två:

#### Lokalt datalager
Den första lösningen bygger på att man ser query-resultatet som en grund för ett lokalt datalager och flyttar över resultatet till tabeller i en lokal relationsdatabas. Det här används för att få ut data till webbversionen av analysverktyget SpotFire, som vi erbjuder alla deltagande organisationer med poster i SwePub.

#### Serialisera query-resultatet
När SwePub internt serialiserar data för vidare indexering i Elasticsearch använder vi ett bibliotek som tar ett resultat i Turtle-format, letar reda på vilka tripplar som hör till samma subjekt och slår ihop dessa till en "post" i JSON-LD-format.
TODO: Lägg in exempel i repot hur man gör. Se katalogen serialization i detta Github-repo.


