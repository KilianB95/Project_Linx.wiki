# Functioneel ontwerp
### Kiel halen

## Algemene beschrijving:
   Piratenspel waarin de speler verschillende rollen kan kiezen. Deze rollen hebben allemaal hun eigen unieke voor- en nadelen.
   Als speler is het doel om dorpen te plunderen en hun waardevolle schatten te stelen. Wanneer je klaar bent met het plunderen en looten moet je de loot terugbrengen naar je schip waar je er dukaten voor krijgt en daarvan nieuwe upgrades kan kopen voor je speler.

## Systeemeisen:

Het spel heeft de volgende systeemeisen:

* Windows 10 of hoger
* Schermresolutie van 1920x1080.

## Features:
   ### Rollen
   In het spel zijn 3 rollen waaruit de speler kan kiezen.
   De reden achter 3 rollen is dat de spelers samen moeten werken om hun uiteindelijke doel te kunnen bereiken.
   Door deze rollen bepaalde voor- en nadelen te geven worden de spelers geforceert om met elkaar samen te werken, anders kan je het doel nauwelijks behalen. De rollen zijn als volgt:
   
   1. Tank
   2. Healer
   3. Gunner
   
   ### Algemeen voor alle rollen
   Elke rol heeft een zwaard waarmee zij kunnen aanvallen met de linkermuisknop en een extra voorwerp dat alleen die rol (behalve de Tank) gebruik van maakt (denk bijvoorbeeld aan het genezen van teamgenoten of het geweer van de gunner). Elke rol heeft ook minstens 1 inventarisvakje en de Tank heeft er twee.

   ### Tank
   Heeft meer plek (2 plekken ipv 1) in zijn inventaris en neemt minder schade van vijanden.

   ### Healer
   Kan andere spelers genezen door middel van eten op ze te gooien met de linkermuisknop. Deze genezing richt automatisch op teamgenoten wanneer ze dicht genoeg bij de speler staan en wanneer ze dicht genoeg op de crosshair staan.

   ### Vechter
   De vechter is de enige die op afstand kan vechten met de vijanden door middel van een pistool. Het pistool schiet met de linkermuisknop.

   ### SideQuest
   De SideQuests worden na het starten van de game aangemaakt. De speler(s) kunnen deze quest doen om extra beloningen te krijgen in de vorm van 15 XP per voltooide quest.
   Er zijn 3 sorten quest: 
   1. Kill quest: voor deze quest moet een bepaald aantal enemies verslagen worden.
   2. Heal quest: Deze quest is alleen voor de healer rol. Voor deze quest moet je je teamgenoten healen voor een bepaalde hoeveelheid.
   3. Collect quest: voor deze quest moet je munten verzamelen die de enemies laten vallen als ze verslagen zijn.

## Save file
   Om de voortgang van de speler op te slaan is er een save file feature. In deze save file staan een aantal waardes, zoals de upgrades van de speler, het level van de speler, hoeveel muntjes de speler heeft, hoeveel XP de speler heeft. Wanneer het spel opgestart wordt worden deze waardes uit het bestand gepakt.

## Locaties
   ### Dorp
   Het dorp is de plaats die wordt geplunderd en waar de spelers loot kunnen verzamelen.
   In het dorp zijn er meerdere vijanden die de spelers proberen tegen te houden dat ze hun doel niet kunnen behalen. Deze vijanden schieten op de speler wanneer die dichtbij genoeg is.

   ### Boot
   Dit is de locatie waar de spelers inspawnen, waar ze respawnen en waar ze hun rol kunnen kiezen. Deze ligt bij een haven.

   ### Upgradeshop
   Dit is een kleine winkel bij de haven op het eiland waar spelers upgrades kunnen kopen. Door op het platform te staan en dan op "E" te drukken opent het upgrademenu. Er kan dan op de knoppen gedrukt worden om upgrades voor een bepaald attribuut te kopen.
   Elke upgrade heeft een andere prijs:
   1. Extra damage kost 10 muntjes per level.
   2. Aanvalsnelheidupgrade (geldt niet voor het zwaard) kost 7 muntjes per level.
   3. Extra loopsnelheid kost 5 muntjes per level.
   4. Extra health kost 4 muntjes per level.

## Communicatie
   ### Emotes
   Emotes zijn een universeel communicatiemiddel om met spelers over de hele wereld te kunnen communiceren zonder gebruik te maken van spraak, tekst, of ander taalgebruik. Deze emotes kunnen geselecteerd worden op een emotewiel.
   Een paar voorbeelden voor emotes die voorkomen zijn een boze emote, een help emote en een RIP emote.
   Emotes worden boven spelers weergegeven.
   
   ### Ping
   Via een ping kunnen spelers gemakkelijk een locatie aanwijzen waar iets nodig is. Bijvoorbeeld als een speler veel vijanden ziet of loot, dan kan de speler makkelijk een indicator neerzetten. Een ping kan worden geplaatst door het scrolwiel in te drukken en wordt dan geplaatst bij de crosshair.

## Dukaten
   Dit is het middel om upgrades te kopen. Er vallen muntjes op de grond wanneer een vijand doodgaat en je krijgt muntjes als je kisten inleverd.

## Bots
   ### Vriendelijke AI
   Deze Bots helpen de speler om vijanden te verslaan, dit is zodat spelers nog steeds kunnen spelen ook al zijn er geen andere spelers.
   
   ### Vijandelijke AI
   Deze Bots zijn de vijanden die de spelers/vriendlijke AI aanvallen en zijn het grootste obstakel in het spel.

## Besturing:
De speler loopt met WASD en richt de camera met de muis. Het spel is third-person, wat betekent dat de camera achter de speler staat. De camera kan niet los van de speler draaien, maar de speler kijkt altijd waar de camera naar richt.

* De speler kan schieten en met het zwaard slaan door op de linkermuisknop te drukken.
* Het emotewiel kan opengemaakt worden door Tab ingedrukt te houden. Wanneer Tab losgelaten wordt, wordt het emotewiel gesloten.
* Het rollenbord en de upgradeshop kunnen opengemaakt worden met E wanneer de speler op een bepaald platform staat.
* Er kan door de inventoryvakken worden heen gegaan door te scrollen.
* Door op het scrolwiel te klikken kan er gepingt worden.

## User Interface:

### HUD
Op de HUD staan een aantal dingen:
1. Een muntenteller die optelt wanneer er munten worden opgepakt.
2. Een crosshair om mee te richten.
3. Een XP-balk dat aangeeft hoeveel dicht bij je bent bij het volgende level.
4. Een balk die aangeeft wanneer je weer kan schieten, deze balk gaat van links naar rechts en veranderd langzaam van rood naar groen. Wanneer de balk verdwijnt kan er weer geschoten worden.
5. Een vakje met alle actieve sidequests.

### Player header
Boven de speler staan een aantal dingen:
1. De healthbar die omhoog of omlaag gaat wanneer de health van de speler wordt aangepast.
2. Wanneer een emote geselecteerd is, dan komt deze boven de healthbar te staan.
3. De naam van de speler.
4. Het icoontje van de huidige rol.

## In Game Art Style:
Informatie over de Art Style staat hierin de styleguide.

[Styleguide_pirates.pdf](https://github.com/KilianB95/Project_Linx/files/15416807/Styleguide_pirates.pdf)
