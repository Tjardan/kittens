# Kitten Shuffle · Geluiden voor het poppenhuis

Pak de hele map uit en open **luister.html**. Zoeken, afspelen en wisselen tussen WAV en MP3 werken lokaal. Bij de eerste keer luisteren kun je bijvoorbeeld zoeken op `miauw_hallo`, `goede_zet`, `halsband` of `motief`. Met **Alleen loops** vind je de 71 herhaalbare geluiden. Druk op Esc om te stoppen.

Er zijn **958 unieke geluiden** in 13 groepen. Elk geluid heeft dezelfde bestandsnaam in beide formaten, afgezien van de extensie. De totale speelduur van de masters, met elke loop één keer, is ongeveer 34 minuten.

| Groep | Geluiden | Loops |
|---|---:|---:|
| stem | 240 | 18 |
| lijf | 108 | 2 |
| speelgoed | 89 | 2 |
| menu | 59 | 0 |
| puzzel | 105 | 4 |
| verzorgen | 69 | 7 |
| kleding | 59 | 1 |
| gym | 53 | 5 |
| restaurant | 27 | 3 |
| buiten | 94 | 4 |
| sfeer | 9 | 9 |
| muziek | 22 | 16 |
| extra | 24 | 0 |

## Spelgeluid

De stem zit vooraan. Achter het miauwen blijft plaats voor het zachte contact van pootjes en stof. Een landing heeft een eerste tik en een iets latere, lagere plof. Op porselein hoor je de rand een ogenblik meetrillen. De kat mag zelf in de lucht nog een reactie geven. Houd de stem en de landing daarom als afzonderlijke gebeurtenissen.

Bij een onmogelijke zet schudt een houten speeltje. De acht goede zetten klimmen via C4, D4, E4, G4, A4, C5, D5 en E5. Speel bij een reeks de bestanden op volgorde van hun variantnummer. Voor willekeurige varianten kun je de laatst gespeelde variant één beurt overslaan.

| Kitten | Klank en ritme | Eigen motief |
|---|---|---|
| A · rode cyper | Ronde begroeting, met een kleine aanloop | Speelgoedpiano met twee snelle middentonen |
| B · grijs met wit | Zacht, met wat lucht tussen de klanken | Een dalende klarinetfrase met een voorzichtig slot |
| C · zwart | Lager, met een licht bibberend randje | Een dubbele aanzet in het lage register |
| D · crèmewit | Licht en hoog | Een sprong op het klokkenspel |
| E · lapjeskat | Kort en speels | Drie vlugge tokkels en een antwoord |
| F · siamees | Langer, met een uitgesproken boog | Een draai in een accordeonklank |

De kittenletters staan ook in het veld `stem` van de halsbandjes en de losse motiefjes. De puppyletters horen alleen bij de twee honden. Voor de moederpoes en de puppy’s zoek je in `buiten`. De 24 extra ideeën hebben elk hun eigen zin in `omschrijving`.

## Muziek en overgangen

| Stuk | BPM | Maat | Maten | Tooncentrum |
|---|---:|---|---:|---|
| keuken | 90 | 4/4 | 24 | C |
| puzzelen | 72 | 4/4 | 20 | A |
| gym | 112 | 4/4 | 30 | C |
| verzorgen | 76 | 3/4 | 28 | C |
| aankleden | 92 | 3/4 | 32 | C |
| restaurant | 100 | 4/4 | 28 | A |
| slaapliedje | 64 | 3/4 | 24 | A |
| voorstelling | 108 | 4/4 | 28 | C |

Alle melodieën gebruiken de vijf tonen C, D, E, G en A. De zes korte motieven keren op verschillende tempi terug tussen vraag en antwoord. Het muziekdoosje van 24 seconden staat bij `verzorgen` en is mono.

Start de gewone versie en de versie met `_rustig_loop` tegelijk op dezelfde tijdlijn. De begeleiding volgt in beide bestanden dezelfde aanslagen en de WAV-bestanden van een paar zijn tot op de sample even lang. Gebruik een lineaire overgang van een halve tot een hele maat. Omdat de begeleiding gedeeld wordt kan een overgang met gelijke energie in het midden harder klinken. Laat beide afspeelsnelheden gelijk.

Gebruik WAV voor nauwkeurig herhalen. De MP3 heeft informatie over de opvulling door de encoder. Sommige spelers voegen toch een korte pauze in. De afspeelknop op de luisterpagina gebruikt de lokale mediaspeler van de browser. Geef in het spel zelf de voorkeur aan vooraf gedecodeerde buffers.

## Bestanden en metingen

`manifest.json` is een JSON-array met één object per regel en per geluid. `duur` is de lengte van de WAV in seconden. Het pad is `wav/<groep>/<id>.wav` of `mp3/<groep>/<id>.mp3`. Een loop draagt het achtervoegsel `_loop` en heeft standaard variant 1. De prioriteiten bevatten respectievelijk 578, 235 en 145 geluiden.

- WAV · 48.000 Hz, lineaire PCM, 24 bit. MP3 · 44.100 Hz, constante bitrate van 96 kbps mono of 128 kbps stereo. Alleen muziek en sfeer zijn stereo.
- Alle paren zijn op formaat, naam, afspeelduur en kanalen gecontroleerd. Voor de pieken is het signaal viermaal overbemonsterd, ook na het decoderen van de MP3. De hoogste waarden zijn -4.55 dBTP voor WAV en -4.372 dBTP voor MP3.
- Het laatst gemeten begin ligt bij 1.02 ms in WAV en 0.925 ms bij gedecodeerde MP3, met een drempel van −80 dBFS. De WAV’s beginnen en eindigen op nul. Losse effecten krijgen een eindfade van 8 ms. Loops hebben een korte overgang rond nul om de beweging gaande te houden.
- De opgegeven LUFS zijn gemeten op de master met K-weging en relatieve gating. Voor een effect korter dan 400 ms is alleen de meetbuffer met stilte aangevuld tot 400 ms. De muziekloops meten circa −20 LUFS en de sfeerloops −30 LUFS.
- Het aandeel tussen 250 Hz en 8 kHz is per bestand gemeten. Bij de stereobestanden is ook het monosignaal gecontroleerd. Er is geen galm- of echoprocessor toegevoegd.

## Herkomst, gebruik en grenzen

Dit pakket is nieuw voor Kitten Shuffle gemaakt. Geluiden van dieren, voorwerpen, kamers en losse instrumenttonen zijn met OpenAI Sound gegenereerd. De opnamen zijn geselecteerd, geknipt en bewerkt. Voor beweging, resonanties, toonverlopen en muzieklagen zijn daarnaast digitale klankmodellen gebruikt. De melodieën zijn voor dit spel gecomponeerd. Er zijn geen externe samplebibliotheken, bestaande nummers, menselijke stemmen of gedownloade opnamen als bron gebruikt.

Je kunt de geluiden in het openbare spel verwerken en bewerken. Er zijn voor dit pakket geen afzonderlijke samplelicenties of vergoedingen aan derden toegevoegd. De toepasselijke [OpenAI-gebruiksvoorwaarden](https://openai.com/policies/eu-terms-of-use/) gelden. AI-uitvoer kan op andere uitvoer lijken. Er is geen garantie van exclusiviteit of onafhankelijke juridische vrijwaring. Zie ook [geluid genereren voor games](https://help.openai.com/nl-nl/articles/20001764-generating-sound-in-chatgpt-and-codex).

Alle gevraagde groepen zijn vertegenwoordigd. De klanken zijn ontworpen met gegenereerde bronnen. Het zijn geen veldopnamen van zes afzonderlijke levende kittens. Varianten kunnen delen van hetzelfde bronmateriaal gebruiken, gecombineerd met andere articulaties, timing of lagen. Vooral de ademgeluiden, de kleine pufjes en de zwiepen zijn subtiel en kunnen in een drukke mix op elkaar lijken.

De luistercontrole gebeurde in montages, deels met hoogdoorlaatfilter en op hogere snelheid. Voor lange loops is met vier opeenvolgende herhalingen op verhoogde snelheid en losse overgangen op gewone snelheid gewerkt. De telefoonproef is een filtersimulatie. Er is geen langdurige praktijktest met kinderen of toets op fysieke telefoons uitgevoerd. De pagina heeft geen externe afhankelijkheden. De filterlogica en de bestandsverwijzingen zijn apart getest. Het afspelen via een echte browser kon in deze werkruimte niet worden getest.
