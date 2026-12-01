# Black-out

**Hoe lang houd jij het licht aan?**

Black-out is een serious game over energietransitie en de balans op het stroomnet, gemaakt voor natuurkunde in 4 havo. De speler is wethouder van een fictieve gemeente die elk jaar groeit. De vraag naar stroom groeit mee, maar ruimte, geld en CO₂-ruimte niet. Vroeg of laat gaat het mis: dat is de bedoeling. De score is het aantal jaren dat je het volhoudt.

Speel online: *(link naar GitHub Pages)*

## Zo werkt het

Eén beurt is één jaar, vanaf 2026.

1. **Nieuw jaar.** De gemeente groeit en er gebeurt iets: warmtepompen, een datacenter, een hittegolf, een storing in de gascentrale, een boer die land aanbiedt voor een zonneweide. Bij sommige gebeurtenissen maak je een keuze.
2. **Rekenvraag.** Een korte rekenvraag met getallen uit je eigen gemeente. Een goed antwoord levert geld op; een reeks goede antwoorden steeds meer. Met de hint-knop krijg je een stappenplan, voor de halve beloning.
3. **Bouwen.** Zon, wind (op land en op zee), gas, kern, mestvergisters, batterijen, waterstof, netverzwaring, een verbinding met het buurland, isolatie, slim laden en vraagsturing. Sommige projecten hebben jaren bouwtijd.
4. **Spelen.** Het spel rekent drie typedagen uur voor uur door: een zonnige zomerdag, een gewone winterdag en een windstille, koude winterdag. Is er in een uur te weinig stroom, of zit het net vol, dan volgt een black-out.

**Game over** bij de derde black-out, bij een CO₂-uitstoot van meer dan twee keer de grens, of bij een schuld groter dan een jaarbudget. Aan het eind volgt een eindrapport met grafieken, je uitgaven per categorie, een tijdlijn van je keuzes en een reflectievraag. Het rapport kan als pdf worden opgeslagen.

## In de les (50 minuten)

- 5 min: intro met een demo van één jaar.
- 25 min: spelen, 2 à 3 rondes.
- 15 min: nabespreken. Waarom klapt het altijd? Welke strategie hield het langst? Wat zegt dit over groei en grenzen? Wie betaalt de energietransitie?
- 5 min: exit-ticket.

## Aansluiting op het conceptexamenprogramma havo (SLO, versie 2)

- **Eindterm 11 (B4 Energievoorziening):** keuzes onderbouwen bij opwekking (beschikbaarheid, duurzaamheid), opslag (batterijcapaciteit, energiedichtheid), transport (energieverlies, debiet, netcapaciteit) en apparaten (vermogen, rendement).
- **Denkwijzen:** stabiliteit en verandering (netbalans als dynamisch evenwicht, ET 24), systemen (ET 21), behoud en transport (ET 22), schaal en verhouding (ET 20), patronen en oorzaak-gevolg (ET 18–19).
- **Werkwijzen en vraagstukken:** werken met een black box-model en de beperkingen ervan (ET 33), diagrammen interpreteren (ET 35), een maatschappelijk vraagstuk (ET 25) en een onderbouwd standpunt (ET 30).

Nummers volgens het concept; ze kunnen nog veranderen.

## Techniek

- Eén zelfstandig HTML-bestand (`index.html`) met alle code inline. Werkt offline en op laptop, tablet en telefoon.
- Voortgang, beste score en de namen van gemeente en wethouder worden in de browser bewaard (localStorage).
- Elke speler krijgt een eigen weer- en gebeurtenissenreeks (seed), een eigen gemeentenaam en een wethouder (evenveel vrouwen als mannen).
- De balans is getest met bots die verschillende strategieën over veel seeds spelen.

## Publiceren op GitHub Pages

1. Zet `index.html` in de root van de repository (de naam moet precies `index.html` zijn).
2. Zet GitHub Pages aan via *Settings → Pages* (branch `main`, map `/`).
3. Na een update: hard vernieuwen in de browser (Ctrl+F5 of Cmd+Shift+R).

## Maker

Gijs Koetsenruijter, natuurkundedocent. Gemaakt met hulp van Claude.
