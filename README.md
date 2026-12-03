# Black-out

**Hoe lang houd jij het licht aan?**

Black-out is een serious game over energietransitie en de balans op het stroomnet, gemaakt voor natuurkunde in 4 havo. De speler is wethouder Energie van een fictieve gemeente die elk jaar groeit. De gemeente gebruikt steeds meer elektrische energie, maar ruimte, geld, de capaciteit van het stroomnet en de CO₂-ruimte groeien niet mee. Vroeg of laat gaat het mis: dat is de bedoeling. De score is het aantal jaren dat je het volhoudt. Na 28 jaar ben je de langstzittende wethouder van Nederland (het record staat op naam van Henk Wessel, 27 jaar wethouder in Elburg) en krijg je een standbeeld. Wie het heel goed doet, haalt na 52 jaar zijn pensioen.

Speel online: https://koetsenruijter.github.io/black-out/

## Zo werkt het

Eén beurt is één jaar, vanaf 2026. Er is één niveau; de beste score wordt per browser bewaard.

1. **Nieuw jaar.** De gemeente groeit en er gebeurt iets: warmtepompen, een datacenter, een nieuwe woonwijk, een protest tegen windturbines, een stikstofslot, zonnepanelen op bedrijfshallen, bouwvertraging bij de kerncentrale, collega-wethouders met eigen wensen. Bij sommige gebeurtenissen maak je een keuze. Dezelfde gebeurtenis komt niet binnen drie jaar terug.
2. **Rekenvraag.** Elke paar jaar een korte rekenvraag met getallen uit je eigen gemeente. Een goed antwoord levert geld op; een reeks goede antwoorden steeds meer. Er is een rekenmachine; het stappenplan geeft hints (formule en eenheden, niet omgeschreven), maar wie het opent krijgt de halve beloning. Het juiste antwoord wordt met het goede aantal significante cijfers getoond.
3. **Bouwen.** In het eerste jaar kun je alleen zon op daken, windturbines, een gascentrale, een batterij en netverzwaring kiezen; daarna komt er elk jaar of twee iets bij. In vijf tabbladen:
   - *Zon en wind:* subsidie voor zonnepanelen op daken, zonneparken (eerst op land, daarna drijvend op het water), windturbines op land en wind op zee.
   - *Centrales:* gascentrale (bouwen, sluiten of ombouwen naar waterstof; nieuwe gascentrales zijn vanaf 2040 verboden), biomassacentrale, mestvergisters (groen gas: eerst voor de gascentrale, de rest voor hybride warmtepompen in oude huizen) en een kerncentrale (10 jaar bouwtijd, met kans op bouwvertraging).
   - *Opslag:* batterijen (één knop: 5 MW en 20 MWh, dus 4 uur vol vermogen; opslag voor één dag; laden met een overschot, en bij een dreigend tekort 's nachts ook met gas of inkoop die over is, om de avondpiek op te vangen) en een waterstofinstallatie (opslag voor het seizoen, laadt alleen met een overschot, wordt vanaf 2035 elk jaar 3 % goedkoper; eerst voor de windstille dagen, de rest voor de gewone winterdagen).
   - *Net en inkoop:* netverzwaring (+20 MW, 2 jaar bouwtijd: vooruitdenken) en energie van buiten de gemeente kopen. Op een windstille dag is inkoop overal duur (gascentrales bepalen dan de prijs), dus gaat eigen gas dan voor.
   - *Besparen:* isolatie, slimme apparaten (slim laden en slimme warmtepompen) en vraag sturen (kleinere aansluitingen en gebruik verschuiven). Alle drie in rondes, zodat je er de hele termijn mee bezig blijft.

   Bij elke optie zie je hoeveel je al hebt, wat het kost en hoe lang het bouwen duurt. De grafieken laten meteen zien wat een keuze doet. Projecten met een lange bouwtijd, zoals een kerncentrale, tellen pas mee als ze klaar zijn.
4. **Doorrekenen.** Het spel rekent drie typedagen uur voor uur door: een zonnige zomerdag, een gewone winterdag en een windstille, koude winterdag. Is er in een uur te weinig vermogen, of zit het net vol (netcongestie), dan volgt een black-out.

Op de kaart groeit de gemeente zichtbaar mee; bij elk nieuw jaar zie je eerst even de kaart. De kaart is losjes geïnspireerd op Hoogeveen (elke gemeente een beetje anders): een spoorlijn met station in het noorden, een noord-zuid hoofdweg die naar het zuiden afbuigt, een oost-west hoofdweg met het bedrijventerrein, de oude kern met een kruis van straten en de kerk, een rechte vaart en een plas linksonder. Kerncentrales staan aan het water (koelwater), boerderijen en windturbines blijven buiten de stad, en onder de hoogspanningslijnen wordt niet gebouwd. Je kunt inzoomen en met de muis zien wat er staat.

**Game over** bij de derde black-out, bij een CO₂-uitstoot van meer dan twee keer de grens, of bij een schuld groter dan een jaarbudget. Daarna kun je toch doorspelen; dat telt niet mee voor je score. Aan het eind volgt een eindrapport met een kaart van je gemeente en het aantal inwoners, grafieken, je uitgaven per categorie, een tijdlijn van je keuzes en een reflectievraag. Het rapport kan als pdf worden opgeslagen.

## Routes: vier manieren om het licht aan te houden

De routes in het spel volgen de vier scenario's van de netbeheerders voor een klimaatneutraal energiesysteem in 2050 (II3050, tweede editie, 2023). Handig voor de nabespreking: welke route heb jij eigenlijk gespeeld?

| Route in het spel | Scenario II3050 | Wat je bouwt | Wat je ervan leert |
|---|---|---|---|
| Nationaal groot | Nationaal Leiderschap | wind op zee, netverzwaring, eigen waterstof als seizoensopslag | veel zee-wind vraagt een zwaar net en opslag voor windstille weken |
| Samen met Europa | Internationale Handel | inkoop van buiten, biomassa (geïmporteerde houtpellets) | je bent afhankelijk van anderen; op een windstille dag is het overal krap en duur |
| Zelf en lokaal | Decentrale Initiatieven | zon, wind op land, batterijen, eigen waterstof, groen gas uit mest, slimme apparaten, isolatie | ruimte is de grens; de winter is het moeilijkst |
| Kern als basis | (geen eigen scenario; in de scenario's een beperkte rol) | kerncentrale, aangevuld met gas of opslag voor de pieken | basislast tegenover flexibel vermogen; lange bouwtijd |

Gemeten met bots die zich aan één route houden (sterke speler): kern en nationaal halen vrijwel altijd 40 jaar, Europa meestal, lokaal zelden. Zonder een van de grote bronnen (zee, kern of import) wordt het in de winter krap; dat klopt met de scenario's, waarin ook het decentrale scenario op het landelijke net leunt. Een mix van routes werkt het best.

## In de les (50 minuten)

- 5 min: intro met een demo van één jaar.
- 25 min: spelen, 2 à 3 rondes.
- 15 min: nabespreken. Waarom klapt het altijd? Welke strategie hield het langst? Wat zegt dit over groei en grenzen? Wie betaalt de energietransitie?
- 5 min: exit-ticket.

**Let op bij de nabespreking:** de gemeente groeit in het spel steeds sneller. Dat is bewust, zodat het spel altijd een keer eindigt. In werkelijkheid verwacht het CBS dat Nederland blijft groeien, maar steeds langzamer: naar ongeveer 20,6 miljoen inwoners in 2070 (Kernprognose 2025–2070). Een mooie vraag voor leerlingen: wat zou er gebeuren als de groei stopt?

## Aansluiting op het conceptexamenprogramma havo (SLO, versie 2)

- **Eindterm 11 (B4 Energievoorziening):** keuzes onderbouwen bij opwekking (beschikbaarheid, duurzaamheid), opslag (batterijcapaciteit, energiedichtheid), transport (energieverlies, debiet, netcapaciteit) en apparaten (vermogen, rendement).
- **Denkwijzen:** stabiliteit en verandering (netbalans als dynamisch evenwicht, ET 24), systemen (ET 21), behoud en transport (ET 22), schaal en verhouding (ET 20), patronen en oorzaak-gevolg (ET 18–19).
- **Werkwijzen en vraagstukken:** werken met een black box-model en de beperkingen ervan (ET 33), diagrammen interpreteren (ET 35), een maatschappelijk vraagstuk (ET 25) en een onderbouwd standpunt (ET 30).

Nummers volgens het concept; ze kunnen nog veranderen.

## Techniek

- Eén zelfstandig HTML-bestand (`index.html`) met alle code inline. Werkt offline en op laptop, tablet en telefoon.
- Voortgang, beste score en de namen van gemeente en wethouder worden in de browser bewaard (localStorage).
- Elke speler krijgt een eigen weer- en gebeurtenissenreeks (seed), een eigen gemeente met eigen kaart, en een wethouder (evenveel vrouwen als mannen).
- De balans is getest met bots op vijf niveaus, van willekeurig klikken tot ver vooruitdenken, met en zonder kerncentrale. In een gemengde klas haalt ongeveer 26 % de 40 jaar en 12 % het pensioen. Sterke spelers halen het pensioen langs verschillende routes (kern, of wind op zee met waterstof). Een kerncentrale is een gok: je betaalt 10 jaar lang € 14 mln per jaar voordat hij stroom levert, en de bouw kan vertraging oplopen. Goede spelers met kern halen vaker het pensioen, maar gaan ook vaker onderweg failliet. De meeste rondes eindigen door een te hoge CO₂-uitstoot; de meeste black-outs vallen op de windstille, koude dag, als gas en inkoop tekortschieten.

## Maker

Gijs Koetsenruijter, natuurkundedocent. Gemaakt met hulp van Claude.
