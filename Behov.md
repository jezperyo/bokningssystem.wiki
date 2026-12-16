Behoven kommer från kundcaset om Hårresande AB och det som Britt-Marie säger att salongen behöver.

## Behov per roll
| Roll | Behov | Problemet bakom |
| --- | --- | --- |
| Britt-Marie | Registrera kunder och hitta dem igen | Tre kunder heter Anna Andersson, vilket gör så att kunderna förväxlas |
| Britt-Marie | Se dagens bokningar med kund, frisör, behandling och betalning | Bokningarna ligger i kalenderbok, Excel och post-it-lappar, vilket gör så att man inte har någon överblick |
| Britt-Marie | Se vem som inte har betalat | Kvitton ligger i en låda och ingen vet vem som har betalat vad |
| Frisör | Boka kunder på lediga tider utan dubbelbokningar | Ronny bokade in två kunder samtidigt eftersom inget stoppade det |
| Frisör | Behandlingar med fast tid och pris | Kim bokar för kort tid eftersom tiden inte var bestämd i förväg |
| Kund | Att bokningen finns kvar | En bokning försvann ur kalendern, vilket gör så att kunden kommer till plats utan en bokad tid |

## Antaganden
- Kunden skiljs åt med telefon nummer, eftersom flera kunder kan ha samma namn och byta efternamn.
- Varje behandling har ett fast tid och pris som Britt-Marie bestämmer.
- En frisör kan bara ha en kund i taget.
- Betalning med kort eller Swish registreras bara i systemet och tas inte emot på riktigt.

## Uppdelning
Vi delade upp området Bokningar i mindre user stories eftersom det är det största området och det som löser dubbelbokningarna.

1. Se vilka tider som är lediga hos en frisör så att jag kan hitta en tid till kunden.
2. Boka en kund på en ledig tid så att kunden får en tid.
3. Systemet stoppar dubbelbokningar så att jag inte får två kunder samtidigt.
4. Kunna avboka en tid så att tiden blir ledig igen.

Vi delade efter funktion, vilket gjorde så att varje story ger användaren något att se eller använda.

## Prioritering
> MVP:n är att registrera kunder, boka utan dubbelbokning, registrera betalning och se dagens bokningar, eftersom det är de problem som Britt-Marie har störst nytta av att få lösta först. Bokningar bygger på kunder och behandlingar, vilket gör så att det måste finnas innan resten fungerar. Betalning är med i MVP:n eftersom Britt-Marie säger att det viktigaste är att kunderna betalar. Sedan kommer avbokning och dagens intäkter. Självbokning för kunderna får vänta eftersom Britt-Marie själv säger att det kan vänta.