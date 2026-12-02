# Pitch 1: Level UP Sportcoaching

Script, ongeveer 2 minuten 30. Zeg het in eigen woorden, lees het niet voor. Op Canvas voor dinsdag 1 december, 23:59.

---

Level UP Sportcoaching moet AI nog niet gebruiken om de weekverslagen van sporters te analyseren. Mijn advies is: nog niet. Ik raad het wel aan zodra één van twee dingen klopt.

Mijn tool leest de notities van een sporter over één week. Hij zegt hoe zwaar de week was, of de sporter genoeg herstelde, en wat er volgende week moet gebeuren.

De winst is groot. De coach bespaart ongeveer 7 uur per week bij 25 sporters. Met de hand is dat 500 minuten, met de tool 78 minuten. De tool kost ongeveer 67 euro per jaar.

Maar mijn tool leest de notities nog niet goed genoeg. Hij haalt 28 op 30 juist op inputs die ik kende. Op nieuwe, vage inputs haalde hij maar 5 tot 6 op 10. En vage notities zijn precies wat ik verwacht. Sporters zullen na elke training waarschijnlijk geen uitgebreide beschrijving willen schrijven.

Eerste voorwaarde: de tool leest zulke vage notities correct. Ik adviseer het wel als hij 9 op 10 haalt, op alle soorten inputs.

Tweede voorwaarde: de koppeling met Strava werkt goed. Strava geeft feiten: de hartslag, de duur en de hartslagzones. De sporter hoeft niets in te vullen. Maar de sporter heeft Strava Plus nodig, en dat is betalend. Wil minder dan de helft van de sporters dat nemen, dan werkt dit niet.

Mijn zwakste cijfer is de tijdwinst. De 7 uur hangt af van 20 minuten per sporter met de hand. Dat is mijn schatting. Heeft de coach minder dan ongeveer 7 minuten nodig, dan zeg ik ook nee. Daarom laat ik hem één week zijn tijd per sporter noteren.

---

## Bronnen voor mezelf

- 7 uur, 500 min, 78 min: `build/waarde.md`
- 67 euro per jaar: `build/kosten.md`
- 28 op 30: `build/foutmarge.md`
- 5 tot 6 op 10: `build/v7-eerlijke-test.md`
- Strava België: €69,99 per jaar, €34,99 voor een geverifieerde student (strava.com/pricing, 25 november 2026)
- De 7 minuten per sporter is een berekening: winst = 23,3 × minuten − 45, bij 2 uur winst per week.
