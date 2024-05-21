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

Er zijn twee manieren onderzocht voor het spawnen van objecten: instantiëren en Object Pooling. Instantiëren is een manier van het object spawnen zonder dat het object al in de game staat, wat voor performance issues kan zorgen na mate het vaker wordt geïnstantieerd. Alleen wegens deze reden hebben wij al gekozen voor Object Pooling, omdat het efficiënter is en de objecten staan van te voren al in de game waardoor je de objecten niet hoeft te instantieren maar dat je de objecten actief of inactief zet. Dat is beter voor de performance, omdat je hierdoor geen lag spikes krijgt. Object Pooling kan voor veel verschillende dingen worden gebruikt, zoals vijanden, munten, kogels, etc.

## Water Shader

Met de water shader hebben we twee manieren van onderzocht. Via blender een water shader te maken en die dan te implementeren in Unity of gebruik maken van graphics programming. We gekozen voor graphics programming, de reden die hierachter zit heeft te maken met performance. Het was makkelijker om deze van lagere kwaliteit te maken. Als je een model met Blender maakt zit je vast aan de polygonen en de shaders. De shaders maken het ook zwaar voor het spel, vooral als je te maken hebt met een 5 seconden in laadtijd. Hierom werd de keuze gemaakt om graphics programming  te gebruiken waarmee we de shader qua performance impact naar beneden kunnen halen. Het werkt efficienter geeft veel minder probleme met performance. Om dit na te checken hebben we ook gebruik gemaakt van de ingebouwde [profiler](https://docs.unity3d.com/Manual/Profiler.html) die in Unity zelf zit en konden hierdoor makkelijk kijken of het een enorme impact heeft gehad op performance.

## AI Friendly/Enemy

Hierin hebben wij bekeken naar 2 verschillende mogelijkheden, GOAP en NavMeshAgent. In ons onderzoek hadden we eerst gekeken naar GOAP Goal Orientated Action Planning, GOAP houdt in dat de AI een goal heeft die, die wilt behalen als de AI zijn doel heeft behaald gaat hij kijken wat zijn volgende doel is. klinkt heel makkelijk zou je zeggen, in ons onderzoek kwamen we er achter hoe abstract en hoe moeilijk GOAP in elkaar zit. en ook wat de voordelen en nadelen er van zijn. De voordelen zijn dat je veel meer uit je AI kan halen en veel abstracter bepaalde functies en goals kan toepassen bij de AI waardoor de AI veel meer kan doen. In NavMeshAgent is een ingebouwde systeem in unity zelf. Dit systeem is juist heel fijn om mee te werken je kan simpel en snel een AI creeëren, waardoor je minder tijd kwijt bent aan het maken van AI, wat een groot voordeel is, een nadeel van NavMeshAgent is, is dat alles wat je wilt bereiken veel verder moet kijken en dat je soms wat harder moet coderen om je doel te bereiken met de AI. Alleen het is wel gemakkelijker om het toe te passen. We hebben uiteindelijk gekozen voor de NavMeshAgent puur omdat het gemakkelijker is daarnaast ook beter te begrijpen is en beter toe te passen is dan de GOAP, GOAP is erg lastig om te te passen het begrijpen van GOAP hoe het wordt uitgelegd, alleen het allemaal functioneel maken en het allemaal toe te passen is echt heel erg moeilijk, We hebben het nagelopen en het zou meer tijd van ons vergen dan we eigenlijk hebben. Daarom hebben we gekozen voor de NavMeshAgent die ook goed werkt bij ons in het project waardoor we toch verder zijn gekomen om een functioneel game te hebben met enemy en friendly AI. 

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
De speler gebruikt de emote wheel om emotes op te roepen, door op tab te drukken zodat er een wiel met emotes op het scherm komt en een emote kan kiezen zodat hij/zij met andere spelers kan communiceren.

![AccesEmoteWheel](https://github.com/KilianB95/Project_Linx/assets/70955143/86483265-f5c0-4410-96c3-5e71db5d89f8)


hier word de de duratie van dat de emote te zien is en word de animatie die bij de emote hoort ook afgespeeld

![EmoteBubble](https://github.com/KilianB95/Project_Linx/assets/70955143/a875b42f-20ca-46cd-acfe-3b191881d3dc)



## Upgrade Shop:
De speler kan in de upgrade shop attributen verbeteren door met een bepaald aantal coins die hij/zij heeft opgepakt tijdens het spelen.
De upgrades hebben allemaal een eigen cost, bijvoorbeeld een upgrade voor health cost 10 coins en een upgrade voor damage cost 3, zodra een upgrade is gekocht word de nieuwe value van de attribuut opgeslagen in de playerdata op deze manier word de verandering onthouden in de game waardoor er geen data verloren gaat als je de game afsluit.

![UpgradeShop](https://github.com/KilianB95/Project_Linx/assets/70955143/1c1a5e6b-8fc3-4192-b126-2298488f6b96)

![UpgradeShop2](https://github.com/KilianB95/Project_Linx/assets/70955143/317b6dd6-6326-459c-9176-4add208234d5)

## Side-Quest:
De speler kan extra quests doen tijdens het spelen van de game extra rewards te krijgen (coins) om met de extrarewards weer dingen te kunnen kopen in de ingame shop, er zijn 3 type side-quests (kill, heal en collecting quests) de quest worden op start van de game random gekozen.
in de SideQuestSystem worden alle value van welke type quests en of er al een 3 quests active zijn 

![SideQuestSystem](https://github.com/KilianB95/Project_Linx/assets/70955143/68d7a598-9d20-4f52-b3f5-0fa06ee60fbe)

in de ActiveQuest worden de quest gerandomiseerd en word er gekeken of er progress word gemaakt met de quests die active zijn

![ActiveQuest1](https://github.com/KilianB95/Project_Linx/assets/70955143/fbf80b49-0d43-434e-97b1-75431aa0d128)


![ActiveQuest2](https://github.com/KilianB95/Project_Linx/assets/70955143/882ca480-80bc-448d-954a-fa04c9c4f287)