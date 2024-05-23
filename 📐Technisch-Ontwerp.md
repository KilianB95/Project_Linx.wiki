# Technisch Ontwerp

## Movement
Unity heeft een paar verschillende soorten inputsystemen, de onderzochte inputsystemen zijn: het [InputSystem](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.8/manual/index.html) (aparte package) en de [InputManager](https://docs.unity3d.com/Manual/class-InputManager.html).

Uiteindelijk is gekozen voor de InputManager, omdat deze makkelijker te gebruiken is dan het InputSystem. Het InputSystem is een stuk flexibeler en kan meerdere inputapparaten ondersteunen (denk aan controllers, muis en toetsenbord, etc.), maar voor een HTML5-game is dit onnodig. Het betekent ook extra scripts en een grotere bestandsgrootte, wat juist belangrijk is om kleiner te houden in een HTML5-game.

Verder wordt een [CharacterController](https://docs.unity3d.com/ScriptReference/CharacterController.html ) gebruikt. De CharacterController heeft dingen zoals een ingebouwde check of de speler op de grond staat (dit bespaart veel tijd met tags op alle objecten te zetten) en een systeem voor traptredes.

![image](https://github.com/KilianB95/Project_Linx/assets/43441605/db6f08b0-9198-4bd7-bf77-e3b1bd36848d)

## Save file
Er zijn twee soorten save files onderzocht, PlayerPrefs en JSON (de enige andere optie waren plugins). PlayerPrefs is ingebouwd door Unity, maar uiteindelijk is voor JSON gekozen omdat we met JSON wat moeilijkere datatypes kunnen opslaan. PlayerPrefs slaat ook dingen op in het Windows register, wat problemen kan veroorzaken als de savedata erg groot wordt.

PlayerPrefs gebruikt ook een Key en Value en je moet elk stukje data apart aanvragen. Als je veel data moet opvragen kan dit dus erg veel code worden en moet je erg veel Keys onthouden. Met JSON zijn het gewoon simpele variabelen, JSON is overigens ook sneller.

Dingen in het Windows register op te slaan is ook niet handig voor multiplayer spellen, omdat alle data van alle spelers dan steeds word vervangen. Met JSON bestanden kan data makkelijker per speler worden opgeslagen.

## Object Pooling

Er zijn twee manieren onderzocht voor het spawnen van objecten: instantiëren en Object Pooling. Instantiëren is een manier van het object spawnen zonder dat het object al in de game staat, wat voor performance issues kan zorgen na mate het vaker wordt geïnstantieerd. Object Pooling is een manier van objects spawnen waarbij het spel ze gelijk in de game zet wanneer het spel aan wordt gezet en dan onmiddelijk uitgezet wordt. Wanneer deze objecten dan nodig zijn worden ze aangezet en wanneer ze niet meer nodig zijn worden ze weer uitgezet.

Om de performance redenen hebben wij gekozen voor Object Pooling. Object Pooling wordt door veel verschillende dingen gebruikt, zoals vijanden, munten, kogels, etc.

Er is een onzichtbaar gameobject in de scene gezet en daar staat een script. Daar zet je de prefabs in en het aantal dat ingespawned moet worden.
En wanneer de game aangezet word, worden deze gameobjecten ingeladen in de game, dan staan ze nog op non-actief, totdat ze worden aangeroepen om ingespawned te worden. Bijvoorbeeld als je een muntje hebt de muntjes worden pas zichtbaar op het moment dat de enemy is uitgeschakeld en wanneer je ze oppakt heb je ze in bezit. Dan krijgt de speler een value met hoeveel muntjes die heeft en de muntjes die dus zichtbaar waren worden weer van actief op non-actief gezet. Zodat ze herbruikbaar zijn voor als er weer een enemy of meerdere enemies worden uitgeschakeld.

<details>

<summary> Code snippet ObjectPooling </summary>

![image](https://github.com/KilianB95/Project_Linx/assets/70953273/2eec49ce-1c2a-43e5-958c-33d35367e3e9)

</details>

<details>

<summary> ObjectPooling script in de inspector </summary>

![image](https://github.com/KilianB95/Project_Linx/assets/70953273/bb6af518-e697-4ba5-9175-41e6fd4ee28d)

</details>

## Water Shader

Met de water shader hebben we twee manieren onderzocht. Via Blender een water shader te maken en die dan te implementeren in Unity of gebruik maken van graphics programming. We hebben gekozen voor graphics programming, omdat dit beter is voor de performance van het spel. Het was makkelijker om deze van lagere kwaliteit te maken dan als je een model met Blender maakt. Daar zit je vast aan de polygonen en de shaders die een grote impact op performance hebben. De shader werkt best simpel je hebt 3 punten een punt a , b en een c, die 3 punten worden via code lijnen naar elkaar toegetrokken wat een driehoek maakt waardoor je op 1 vierkant 3 driehoeken hebt zitten die krijgen noise effect dat noise effect wordt via value's naar beneden gehaald. Waardoor je een een golvend effect krijgt en dat wordt uitgebreid op de lengte en breedte waardoor het effect smoother wordt. De shader wordt daarnaast ook pas aangeroepen als de game start, dan staat het water shader er gelijk in, hieronder zal ik ook laten zien met code snippets hoe het in elkaar zit qua code.

<details>

<summary> Code snippet water shader generator </summary>

![image](https://github.com/KilianB95/Project_Linx/assets/70953273/ef585399-7916-4720-b0a2-24a7acfc27e9)

</details>

<details>

<summary> code snippet van het noise effect </summary>

![image](https://github.com/KilianB95/Project_Linx/assets/70953273/2a73807d-2d03-40f2-8561-bcda36448758)

</details>

## AI Friendly/Enemy

Hierin hebben wij gekeken naar 2 verschillende mogelijkheden: GOAP (Goal Orientated Action Planning) en NavMeshAgent. 

In ons onderzoek hadden we eerst gekeken naar GOAP. GOAP houdt in dat de AI een goal heeft die hij wilt behalen. Als de AI zijn doel heeft behaald gaat hij kijken wat zijn volgende doel is. In ons onderzoek kwamen we erachter hoe abstract en hoe moeilijk GOAP in elkaar zit en ook wat de voor- en nadelen ervan zijn. De voordelen zijn dat je veel meer uit je AI kan halen en veel abstracter bepaalde functies en goals kan toepassen. 

NavMeshAgent is een ingebouwd systeem in Unity zelf. Dit systeem is juist heel fijn om mee te werken, je kan simpel en snel een AI creeëren, waardoor je minder tijd kwijt bent aan het maken van AI. Een nadeel van NavMeshAgent is dat er af en toe een paar dingen hardcoded moeten zijn om je doel te bereiken. 

We hebben uiteindelijk gekozen voor de NavMeshAgent puur omdat het gemakkelijker is, beter te begrijpen is en beter toe te passen is dan de GOAP. GOAP was te lastig om toe te passen voor dit project. We hebben het nagelopen en het zou meer tijd van ons vergen dan we eigenlijk hebben. Daarom hebben we gekozen voor de NavMeshAgent waardoor we toch verder zijn gekomen om een functioneel spel te hebben met enemy en friendly AI. 

Hoe werkt de NavMeshAgent, dit is een ingebouwde package in Unity zelf. Als je er gebruik van maakt moet er een NavMeshAgent op het terrein staan van waar de enemies, friendlies en de speler opstaan, daarmee kan je de vloer mee baken waardoor je area's krijgt waar er op gelopen kan worden, dat heeft te maken met de steilheid van bijvoorbeeld een heuvel, berg of als er objecten in staan zoals huizen, stenen, bomen etc... de enemies en friendlies krijgen ook een NavMeshAgent alleen die heeft een net andere betekenis, deze is er om te begrijpen waar en hoe ze kunnen lopen. zelf via code ga je er dieper op in en maak je het uitgebreider waardoor de ai completer gemaakt wordt en de functionaliteiten in toegepast worden. Daarnaast komt er ook bij kijken de NavMeshAgent obstacle, deze staan op de stenen, bomen , huizen etc... dit geeft aan voor de ai dat dit een obstacle is wat in de weg staat en niet door heen gelopen kan worden en dat er een pad om heen gemaakt moet worden. De ai maakt ook willekeurig zijn eigen pad wat toegepast is door middel van code.
Hieronder laat ik een paar code snippets zien hoe de ai werkt en hoe hun functionaliteiten ervan zijn.

<details>

<summary> Enemy ai code snippet </summary>

![image](https://github.com/KilianB95/Project_Linx/assets/70953273/ee1c0585-5974-4ccb-a09c-c4d1d0f0a199)

</details>

<details>

<summary> Friendly ai code snippet </summary>

![image](https://github.com/KilianB95/Project_Linx/assets/70953273/26ffd21e-6178-466f-8d7b-f537c4b5cd6a)

</details>

# Loot
Loot is opgesplitst in 2 delen: Muntjes en kisten.

De muntjes vallen uit vijanden wanneer deze dood zijn en kunnen opgepakt worden door de speler. Elke vijand laat 3-5 muntjes vallen, deze krijgen een velocity direct omhoog en daarna worden ze in een cirkel om de vijand heen gezet. Hierdoor lijkt het alsof de enemy een zootje muntjes laat vallen.

![image](https://github.com/KilianB95/Project_Linx/assets/43441605/01d52a87-29bb-4719-9a7e-675961560a98)

Wanneer het spel gestart wordt spawnen er een aantal (in dit geval 5) kisten op een aantal van te voren gemaakte spawnplekken. Het spel kiest willekeurig één van deze spawnplekken en zet daarna een kist daar.

# Rollen:

## Gunner:
De Gunner heeft een geweer, wanneer de speler op de linkermuisknop klikt dan schiet het spel een raycast recht naar voren. Deze raycast kijkt of het een gameobject met de enemy tag raakt en doet dan damage op de enemy. Wanneer de speler schiet, dan wordt er ook een kogelmodel afgeschoten. Dit model komt vanuit het pistool en is alleen visueel.

![image](https://github.com/KilianB95/Project_Linx/assets/43441605/86eb6226-f6a7-451a-aae8-0d22b00b4efa)


## Healer:
Als de speler op de linkermuisknop klikt, dan wordt een voorwerp met een boog naar het doelwit gegooit. Dit gebeurt door middel van een [spline](https://docs.unity3d.com/Packages/com.unity.splines@1.0/manual/getting-started-with-splines.html) (aparte package). Het begin van deze Spline wordt op de speler gezet en het einde op het doelwit. Door middel van een brezier wordt dit een boog gemaakt. De boog wordt dynamisch aangepast gebaseerd op hoe ver weg de speler is van het doelwit. De x-waarde van de TangentOut (dit bepaald hoe de boog eruitziet) is de afstand tussen de speler en het doelwit gedeeld door 10, terwijl de y- en z-waardes de afstand tussen de speler en het doelwit gedeeld door 2 is.

De crosshair van de healer wordt automatisch gezet op de dichtsbijzijnde friendly bij de crosshair. Het script (HealTargeter.cs) zet alle spelers in een list. Het script kijkt bij elke friendly of deze zichtbaar is en of deze niet verder is dan de maximale afstand (zodat de speler niet iemand aan de andere kant van de wereld kan genezen). Daarna wordt de afstand tussen de friendly (op het scherm, niet in de wereld) en de crosshair gepakt. Het spel kijkt dan of de friendly dichterbij de minimale afstand is. Deze minimale afstand wordt als eerst op oneindig gezet, maar daarna wordt deze gezet naar de afstand tussen friendly en crosshair die hiervoor is berekent. Hierdoor kijkt het script of de volgende friendly in de List dichterbij is dan de vorige. Uiteindelijk wordt de allerkleinste dan hieruit gepakt. Het spel kijkt ook of de friendly niet verder is dan de maximale afstand tussen de friendly en crosshair.

Als deze vorige 2 checks dan juist zijn, dan wordt de dichtsbijzijnde speler teruggegeven. Deze wordt vervolgens opgeslagen in een variabele dat het projectielscript ook gebruikt.

### Crosshair targeting flowchart
```mermaid
flowchart TD;
    A(Begin for loop)-->B(Pak friendly uit List);
    B-->C(Is friendly zichtbaar en dichtbij genoeg?);
    C-->|Ja op beide|D(Bereken afstand tussen friendly op scherm en crosshair);
    C-->|Nee op één of meer|B;
    D-->E(Is afstand minder dan minimale afstand van crosshair af en minder dan afstand tussen crosshair en vorig friendly?);
    E-->|Ja op beide|F(Zet de minimale afstand tussen crosshair en vorige friendly naar de afstand tussen deze friendly en crosshair);
    E-->|Nee op één of meer|B;
    F-->G(Eindig for loop)
    G-->H(Geef het gameobject terug dat het dichtsbijzijnde was)
```
<details>

<summary> Heal targeter code snippet </summary>

![image](https://github.com/KilianB95/Project_Linx/assets/43441605/f9a4423a-35c8-4f62-bd1d-9d6ab31b587f)

</details>

<details>

<summary> Spline code snippet </summary>

![image](https://github.com/KilianB95/Project_Linx/assets/43441605/b0878521-ece0-493b-9ad8-8c5805bfad8a)

</details>

# UI
## Emote Wheel:
De speler gebruikt de emote wheel om emotes te gebruiken. Door op tab te drukken komt er een wiel met emotes op het scherm en door op een emote te klikken komt deze op het scherm te staan. Dit wordt gedaan door middel van een functie waar een animator en een sprite mee worden gegeven. De buttons krijgen deze functie toegevoegd in de Awake functie, met de bijbehorende sprite en animator. De sprites zijn opgeslagen in een array.

Wanneer er op de knop geklikt wordt, dan wordt er een UnityEvent uitgevoerd. Deze UnityEvent is in de inspector gezet om de sprite boven de speler aan te zetten en dan te veranderen naar de gekozen emote.

<details>

<summary> Code snippets </summary>

![AccesEmoteWheel](https://github.com/KilianB95/Project_Linx/assets/70955143/86483265-f5c0-4410-96c3-5e71db5d89f8)

![EmoteBubble](https://github.com/KilianB95/Project_Linx/assets/70955143/a875b42f-20ca-46cd-acfe-3b191881d3dc)

</details>

## Upgradeshop:
De speler kan in de upgradeshop attributen verbeteren met een de muntjes die hij/zij heeft opgepakt tijdens het spelen.
De upgrades hebben allemaal een verschillende prijs, bijvoorbeeld een upgrade voor health kost 10 muntjes en een upgrade voor damage kost 3. Zodra een upgrade is gekocht word de nieuwe value van de attribuut opgeslagen in de playerdata. Op deze manier worden de veranderingen onthouden in de game waardoor er geen data verloren gaat als je de game afsluit.

<details>

<summary> Code snippets </summary>

![UpgradeShop](https://github.com/KilianB95/Project_Linx/assets/70955143/1c1a5e6b-8fc3-4192-b126-2298488f6b96)

![UpgradeShop2](https://github.com/KilianB95/Project_Linx/assets/70955143/317b6dd6-6326-459c-9176-4add208234d5)
</details>

## Side-Quest:
De speler kan extra quests doen tijdens het spelen van het spel om extra XP te krijgen. Er zijn 3 type side quests: een quest om vijanden te doden, een quest om teamgenoten te genezen en een quest om loot te verzamelen). De quest word gestart aan het begin van het spel willekeurig gekozen.
In het SideQuestSystem staan alle informatie van de quests, bijvoorbeeld welke tekst er bij welke quests horen.

<details>

<summary> Code snippets SideQuestSystem.cs </summary>

![SideQuestSystem](https://github.com/KilianB95/Project_Linx/assets/70955143/68d7a598-9d20-4f52-b3f5-0fa06ee60fbe)

</details>

In ActiveQuest wordt de quest willekeurig gekozen en wordt ook de voortgang van de quest bijgehouden. Wanneer een quest voltooid is, dan wordt er XP gegeven en een nieuwe quest gekozen.

<details>

<summary> Code snippets ActiveQuest.cs </summary>

![image](https://github.com/KilianB95/Project_Linx/assets/43441605/b752bc03-0b3a-40d7-9e36-603956c5ca46)

![ActiveQuest2](https://github.com/KilianB95/Project_Linx/assets/70955143/882ca480-80bc-448d-954a-fa04c9c4f287)

</details>

## Inventory
De speler's inventory is een simpele array van 4 inventoryvakken. In het eerste vak zit altijd al een voorwerp (het zwaard voor de tank, het pistool voor de gunner en het voorwerp om teamgenoten te genezen voor de healer) en voor de gunner/healer is het tweede vakje het zwaard.

Wanneer er over een lootvoorwerp gelopen wordt, dan wordt deze in het eerstvolgende vrije inventoryvak gezet. In het geval van de tank, zijn het er 2, maar voor de rest van de rollen is het er 1. Deze voorwerpen worden er weer uitgehaald wanneer je de loot verkoopt op de boot.

## Ping
Door op het scrolwiel te drukken kan de speler een ping plaatsen, deze blijft op de camera van de speler gericht. Deze ping blijft boven alles en blijft voor een bepaalde tijd (in dit geval 3 seconden) voordat deze weer weggaat.

## HUD
De HUD bestaat uit een crosshair waar de speler mee kan richten, een XP bar, een muntenteller en (als je de Gunner rol hebt) een reload bar onder je crosshair. Wanneer er geschoten wordt gaat deze bar langzaam van links naar rechts en gaat over van rood naar groen. Dit wordt gedaan door middel van [Color.Lerp](https://docs.unity3d.com/ScriptReference/Color.Lerp.html) met als `t` parameter de tijd totdat het volgende schot kan worden geschoten gedeeld door de fire rate.

<details>

<summary> Code snippet </summary>

![image](https://github.com/KilianB95/Project_Linx/assets/43441605/84dd2e90-b8d8-4a35-817c-e2ee89d0f247)

</details>

Bij de Healer rol verplaatst de crosshair zich naar een doelwit dat het dichtst bij het midden van het scherm staat (zie Healer rol voor functionaliteit).