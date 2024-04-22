# Technisch Ontwerp

## Movement
Unity heeft een paar verschillende soorten inputsystemen, de onderzochte inputsystemen zijn: het [InputSystem](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.8/manual/index.html) (aparte package) en de [InputManager](https://docs.unity3d.com/Manual/class-InputManager.html).

Uiteindelijk is gekozen voor de InputManager, omdat deze makkelijker te gebruiken is dan het InputSystem. Het InputSystem is een stuk flexibeler en kan meerdere inputapparaten ondersteunen (denk aan controllers, muis en toetsenbord, etc.), maar voor een HTML5-game is dit onnodig. Het betekent ook extra scripts en een grotere bestandsgrootte, wat juist belangrijk is om kleiner te houden in een HTML5-game.

Verder wordt een [CharacterController](https://docs.unity3d.com/ScriptReference/CharacterController.html ) gebruikt. De CharacterController heeft dingen zoals een ingebouwde check of de speler op de grond staat (dit bespaart veel tijd met tags op alle objecten te zetten) en een systeem voor traptredes.

[Afbeelding van player movement script die Input Manager gebruikt]

## Save file
Er zijn twee soorten save files onderzocht, PlayerPrefs en JSON (de enige andere optie waren plugins). PlayerPrefs is ingebouwd door Unity, maar uiteindelijk is voor JSON gekozen omdat we met JSON wat moeilijkere datatypes kunnen opslaan. PlayerPrefs slaat ook dingen op in het Windows register, wat problemen kan veroorzaken als de savedata erg groot wordt.

PlayerPrefs gebruikt ook een Key en Value en je moet elk stukje data apart aanvragen. Als je veel data moet opvragen kan dit dus erg veel code worden en moet je erg veel Keys onthouden. Met JSON zijn het gewoon simpele variabelen, JSON is overigens ook sneller.

Dingen in het Windows register op te slaan is ook niet handig voor multiplayer spellen, omdat alle data van alle spelers dan steeds word vervangen. Met JSON bestanden kan data makkelijker per speler worden opgeslagen.

## Object Pooling

Er zijn twee manieren onderzocht voor het spawnen van objecten: instantiëren en Object Pooling. Instantiëren is een manier van het object spawnen zonder dat het object al in de game staat, wat voor performance issues kan zorgen na mate het vaker wordt geïnstantieerd. Alleen wegens deze reden hebben wij al gekozen voor Object Pooling, omdat het efficiënter is en de objecten staan van te voren al in de game waardoor je de objecten niet hoeft te instantieren maar dat je de objecten actief of inactief zet. Dat is beter voor de performance, omdat je hierdoor geen lag spikes krijgt. Object Pooling kan voor veel verschillende dingen worden gebruikt, zoals vijanden, munten, kogels, etc.

## Water Shader

Met de water shader hebben we twee manieren van onderzocht. Via blender een water shader te maken en die dan te implementeren in Unity of gebruik maken van graphics programming. We gekozen voor graphics programming, de reden die hierachter zit heeft te maken met performance. Het was makkelijker om deze van lagere kwaliteit te maken. Als je een model met Blender maakt zit je vast aan de polygonen en de shaders. De shaders maken het ook zwaar voor het spel, vooral als je te maken hebt met een 5 seconden in laadtijd. Hierom werd de keuze gemaakt om graphics programming  te gebruiken waarmee we de shader qua performance impact naar beneden kunnen halen. Het werkt efficienter geeft veel minder probleme met performance. Om dit na te checken hebben we ook gebruik gemaakt van de ingebouwde [profiler](https://docs.unity3d.com/Manual/Profiler.html) die in Unity zelf zit en konden hierdoor makkelijk kijken of het een enorme impact heeft gehad op performance.

## AI Friendly/Enemy

Hierin hebben wij gekeken naar twee mogelijkheden, de [AI planner](https://docs.unity3d.com/2019.3/Documentation/Manual/com.unity.ai.planner.html) en [NavMeshAgent](https://docs.unity3d.com/ScriptReference/AI.NavMeshAgent.html). AI planner is een tool van Unity zelf die net even anders werkt dan de NavMeshAgent. De AI planner werkt door middel van Visual Scripting, waardoor het coderen voor jezelf wegvalt en dat de controle meer ligt met lijnen en stukken bij elkaar te zetten. De NavMeshAgent is ook van Ynity zelf, alleen daar heb je meer de controle over. Hierbij schrijf je zelf je code en maak je ook gebruik van de inspector om het op de objecten te zetten die het nodig hebben. De NavMeshAgent heeft een eigen ingebouwde pathfinder wat scheelt met extra werk. Deze manier van AI werkt ook met het terrein samen. Je kan het terrein baken waardoor de AI weet dat het zijn grond is waar hij op staat en automatisch wordt gezien of de enemy/friendly bots weten waar ze wel en niet kunnen lopen. Het is makkelijker te implementeren en je kan het gemakelijk uitbreiden om de AI slimmer en beter te maken vergeleken met de AI planner. Functioneel gezien is NavMeshAgent ook veel meer efficiënter dan de AI planner.

# Rollen:

## Gunner:
De Gunner heeft een geweer, wanneer de speler op de linkermuisknop klikt dan schiet het spel een raycast recht naar voren. Deze raycast kijkt of het een gameobject met de enemy tag raakt en doet dan damage op de enemy. Wanneer de speler schiet, dan wordt er ook een kogelmodel afgeschoten. Dit model komt vanuit het pistool en is alleen visueel.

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

# UI
## Emote Wheel:

## Upgrade Shop:
De speler kan in de upgrade shop attributen verbeteren door met een bepaald aantal coins die hij/zij heeft opgepakt tijdens het spelen.
De upgrades hebben allemaal een eigen cost, bijvoorbeeld een upgrade voor health cost 10 coins en een upgrade voor damage cost 3, zodra een upgrade is gekocht word de nieuwe value van de attribuut opgeslagen in de playerdata op deze manier word de verandering onthouden in de game waardoor er geen data verloren gaat als je de game afsluit.
