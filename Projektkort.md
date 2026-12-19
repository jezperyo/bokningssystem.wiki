
***
# **Syfte:** 
Syftet är att skapa ett enkelt bokningssystem för frisersalongen Hårresande AB. Systemet ska kunna hjälpa till salongen med att hålla reda på kunder, bokningar, behnadlingar och betalningar. Vi vill göra det lättare för salongen och minska problem som dubbelbokning och försvunna bokningar.

# **Mål:**
Målet är att utveckla ett fungerande bokningssystem där personalen kan registrera kunder, välja behandlingar och boka tider hos olika frisörer. Systemet ska också förhindra dubbelbokningar och göra det möjligt att se dagens bokningar.
Vårt mål som grupp är att samarbeta och skapa ett fungerande bokninssystem för Hårresande AB. Vi har valt att arbeta med kanban metoden för att planera och organisera våra uppgifter. Vi ska använda GitHub Projects för att se vad som behövs göras, vad vi arbetar med och vad som är klart. Vi vill fördela arbetet så att alla i gruppen får bidra och ta ansvar. Vi vill hjälpa varandra när problem uppstår och fokuserar på de viktigaste funktionerna först.

# **Målgrupp:**
Britt-Marie (ägare), frisörerna Ronny, Kim och Laila som använder systemet i salongen, och indirekt salongens kunder.

# MVP
 #### 1. Registrera kunder - Kundens namn, telefonnummer och e-post ska registreras för vidare behandling.
 #### 2. Boka utan dubbelbokning - Kunna se vem och när en kund är bokad hos vilken frisör och neka en dubbelbokning för samma frisör.
 #### 3. Registrera betalning - Britt-Marie vill se tydligt om kunden har betalat eller inte.
 #### 4. Se dagens bokningar - Britt-Marie vill slippa ringa kunder för att kontrollera bokningar och få en överblick över salongens arbete under dagen.

## Metod
#### Kanban
Vi valde kanban metoden för den har en kontinuerligt földe. Vi har mycket kort tid på oss och tycker sprintar kändes onödigt. Vi vill kunna arbeta med en uppgift i taget. Med kanban kan vi enkelt följa arbetet och ändra prioriteringar om det behövs. Vi kan också begränsa hur många uppgifter vi arbetar med samtidigt, så att vi fokuserar på att göra klart det vi har påbörjat med.

## Roller
- Prioritetsägare (företräder Britt-Marie och äger prioriteringen): 
- Flödesansvarig (håller i flödet och mötena): 
- Alla i gruppen utvecklar, granskar pull requests och uppdaterar tavlan.

## Definition of Done
* Granskad pull request.
* Mergad via pull request.
* Pipelinen är grön.
* Acceptance criteria är uppfyllda.

## Avgränsning
- Inga riktiga betalningar. Kort och Swish registreras bara i systemet.
- Inga riktiga sms eller mejl skickas.
- Inga betaltjänster, API-nycklar eller externa databaser. Uppgifter sparas i webbläsaren.
- Kunder som bokar själva ingår inte, eftersom Britt-Marie sa att det kan vänta.

## Regler för flödet
* WIP limit: 2 i Pågår och 2 i Granskas. Tavlan varnar när gränsen passeras, men det är vi som håller den.
* Vi drar alltid den översta storyn i Redo.
* Vi granskar det som ligger i Granskas innan vi drar en ny story.
* Vi flyttar kortet när något händer, inte i efterhand.
* ...
***