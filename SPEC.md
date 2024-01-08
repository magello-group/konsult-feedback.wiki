# Teknisk specifikation
Här kanske vi kan speca upp vad som ska byggas, krav och nice-to-have features som kan byggas framöver.

## Krav
* Inloggning med SSO via AzureAD för våra anställda
* Startsida med val av roll/bakgrund för externa, dvs kund/medarbetare/etc...
* Feedback ska rensas automagiskt för folk som inte längre finns i azureAD (folk som slutat etc) för att undvika gdpr-strul
* Visualisering via s.k spindel-diagram, [exempelvis](https://apexcharts.com/javascript-chart-demos/radar-charts/basic/)
* Konfigurerbara beskrivningar för inmatningsfälten via property-fil eller liknande (obs att endast formulering/stavning ska ändras, INTE vad fältet syftar till, dvs innehållet i det ifyllda ändras inte på detta vis)
* Regresionstester (typ se till att testtäckningen är >80% så folk vågar peta på koden även i framtiden utan att allt rasar)
* Dokumenterade deployment-flöden for great good

## Arkitektur
En första miro-skiss finns [här](https://miro.com/app/board/uXjVNAbSF2k=/?share_link_id=951987600780) (observera att detta bara är tänkt som en start och utfördes utan diskusioner av en person under mellandagarna...) 
![Project Spider](https://github.com/magello-group/konsult-feedback/assets/9447719/bdc1ec99-c1be-415a-b3b5-512de6c68d75)
### Backend
Spring boot känns mer eller mindre givet, och Kotlin så det blir lite mer spicy 
### Frontend
React? 
### Databas
Kan vara värt att fundera på vilken typ av DB som är lämplig, det skulle eventuelt vara bra och kul att köra mongoDB? 
Behövs liquibase?

## Ops
### Byggverktyg
Github actions är nice
### Miljö
Förslagsvis kör vi detta i azure

## Framtid
Om appen fungerar bra och blir uppskattad är tanken att eventuellt paketera och produktifiera denna. Kan vara bra att ha i bakhuvudet under utveckling, så att vi försöker hålla koden förvaltningsbar.
