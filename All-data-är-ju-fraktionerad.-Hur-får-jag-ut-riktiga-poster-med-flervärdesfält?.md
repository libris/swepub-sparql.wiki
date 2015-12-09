Det finns många approacher till detta. SwePubprojektet använder idag två:

#### Lokalt datalager
Den första lösningen bygger på att man ser querysresultatet som en grund för ett lokalt datalager och flyttar över resultatet till tabeller i en lokal relationsdatabas. Det här används för att få ut data till webbversionen av analysverktyget SpotFire, som vi erbjuder alla med poster i SwePub.

#### Serialisera queryresultatet
När SwePub internt serialiserar data för vidare indexering i Elasticsearch använder vi ett bibliotek som tar ett resultat i Turtle-format, letar reda på vilka triplar som hör till samma subjekt och slår ihop dessa till en "post" i JSON-LD-format.
TODO: Lägg in exempel i repot hur man gör. Se katalogen serialization i detta Github-repo


