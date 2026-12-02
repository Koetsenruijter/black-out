# Black-out

**Hoe lang houd jij het licht aan?**

Black-out is een serious game over energietransitie en de balans op het stroomnet, gemaakt voor natuurkunde in 4 havo. De speler is wethouder Energie van een fictieve gemeente die elk jaar groeit. De gemeente gebruikt steeds meer elektrische energie, maar ruimte, geld, de capaciteit van het stroomnet en de CO₂-ruimte groeien niet mee. Vroeg of laat gaat het mis: dat is de bedoeling. De score is het aantal jaren dat je het volhoudt. Na 28 jaar ben je de langstzittende wethouder van Nederland (het record staat op naam van Henk Wessel, 27 jaar wethouder in Elburg) en krijg je een standbeeld. Wie het heel goed doet, haalt na 52 jaar zijn pensioen.

Speel online: https://koetsenruijter.github.io/black-out/

## Zo werkt het

Eén beurt is één jaar, vanaf 2026. Op het startscherm kies je het niveau: **Normaal** of **Moeilijk** (minder geld, netverzwaring duurt 2 jaar, op windstille dagen kun je minder inkopen). Elk niveau heeft een eigen beste score.

1. **Nieuw jaar.** De gemeente groeit en er gebeurt iets: warmtepompen, een datacenter, een nieuwe woonwijk, een protest tegen windturbines, een stikstofslot, collega-wethouders met eigen wensen. Bij sommige gebeurtenissen maak je een keuze. Dezelfde gebeurtenis komt niet binnen drie jaar terug.
2. **Rekenvraag.** Elke paar jaar een korte rekenvraag met getallen uit je eigen gemeente. Een goed antwoord levert geld op; een reeks goede antwoorden steeds meer.
3. **Bouwen.** In het eerste jaar kun je alleen zon op daken, windturbines, een gascentrale, een batterij en netverzwaring kiezen; daarna komt er elk jaar of twee iets bij. In vijf tabbladen:
   - *Zon en wind:* subsidie voor zonnepanelen op daken, zonneparken (eerst op land, daarna drijvend op het water), windturbines op land en wind op zee.
   - *Centrales:* gascentrale (bouwen, sluiten of ombouwen naar waterstof; nieuwe gascentrales zijn vanaf 2040 verboden), biomassacentrale, mestvergisters en een kerncentrale.
   - *Opslag:* batterijen (opslag voor één dag) en een waterstofinstallatie (opslag voor het seizoen). Beide laden alleen met een overschot.
   - *Net en inkoop:* netverzwaring en energie van buiten de gemeente kopen.
   - *Besparen:* isolatie, slimme apparaten (slim laden en slimme warmtepompen) en vraag sturen (kleinere aansluitingen en gebruik verschuiven). Alle drie in rondes, zodat je er de hele termijn mee bezig blijft.

   Bij elke optie zie je hoeveel je al hebt, wat het kost en hoe lang het bouwen duurt. De grafieken laten meteen zien wat een keuze doet. Projecten met een lange bouwtijd, zoals een kerncentrale, tellen pas mee als ze klaar zijn.
4. **Doorrekenen.** Het spel rekent drie typedagen uur voor uur door: een zonnige zomerdag, een gewone winterdag en een windstille, koude winterdag. Is er in een uur te weinig vermogen, of zit het net vol (netcongestie), dan volgt een black-out.

Op de kaart groeit de gemeente zichtbaar mee; bij elk nieuw jaar zie je eerst even de kaart. Elke gemeente ligt aan een meer of aan een rivier, kerncentrales staan aan het water (koelwater) en boerderijen en windturbines blijven buiten de stad. Je kunt inzoomen en met de muis zien wat er staat.

**Game over** bij de derde black-out, bij een CO₂-uitstoot van meer dan twee keer de grens, of bij een schuld groter dan een jaarbudget. Daarna kun je toch doorspelen; dat telt niet mee voor je score. Aan het eind volgt een eindrapport met een kaart van je gemeente en het aantal inwoners, grafieken, je uitgaven per categorie, een tijdlijn van je keuzes en een reflectievraag. Het rapport kan als pdf worden opgeslagen.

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
- Elke speler krijgt een eigen weer- en gebeurtenissenreeks (seed), een eigen gemeente met eigen kaart, en een wethouder (evenveel vrouwen als mannen).
- De balans is getest met bots op vijf niveaus, van willekeurig klikken tot ver vooruitdenken, met en zonder kerncentrale. In een gemengde klas haalt op Normaal ongeveer 35 % de 40 jaar en 13 % het pensioen; op Moeilijk 19 % en 5 %.

## Maker

Gijs Koetsenruijter, natuurkundedocent. Gemaakt met hulp van Claude.
