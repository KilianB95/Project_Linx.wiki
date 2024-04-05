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

Er zijn twee manieren onderzocht voor het spawnen van enemies. Instantiëren en Objectpooling, instantiëren is een manier van dat het object wordt ingespawned zonder dat het object all in de game staat wat voor performance issues na mate het vaker voor geïnstantieerd. Alleen wegens deze reden hebben wij gekozen voor object pooling het is efficiënter en de objecten staan van te voren al in de game waardoor je de enemy of andere objecten niet meteen hoeft in te spawnen maar dat je gebruik maakt van true or false (boolean). Dat is beter voor de performance en de game zelf je krijgt hierdoor geen lag of lag spikes waardoor het altijd constant blijft zonder enige problemen. Object pooling is namelijk ook gemakkelijk te gebruiken voor andere zaken zoals Coins, bullets, treasure chests, etc...

## Water Shader

Met de water shader hebben we twee manieren van onderzocht. Via blender een water shader te maken en die dan te implementeren in unity of gebruik te maken van graphics programming. Zelf hebben we gekozen voor het 2de graphics programming de reden die hier achter zit heeft te maken met de performance het was makkelijker om deze van lager kwaliteit te maken. En met blender als je een model maakt zit je aan de poly's vast en de shaders, de shaders maken het ook zwaar voor het spel. en vooral als je te maken hebt met een 5 seconden in laat tijd. Werd de keuze gemaakt naar graphics programming waarmee we de shader qua performance naar benden kunnen halen waardoor het efficienter werkt en geen performance issues geeft. Om dit na te checken hebben we ook gebruik gemaakt van de ingebouwde profiler die in unity zelf zit. Op die manier konden we ook gemakkelijker bekijken hoe wij de performance zo konden krijgen en dat we alles er uit kunnen halen zonder dat we performance ervoor inleveren.

## AI Friendly/Enemy

AI hierin hebben wij gekeken naar twee mogelijkheden, de AI planner en NavMeshAgent, AI planner is tool van unity zelf die net ff anders werkt dan de NavMeshAgent, de ai planner werkt door middel van Visual scripting waardoor het coderen voor jezelf wegvalt en dat de controle meer ligt met lijnen en stukken bij elkaar te zetten. De NavMeshAgent is ook van unity zelf alleen daar heb je meer de controle over hierbij schrijf je zelf je code en maak je ook gebruik van de inspector om het op te objecten te zetten die het nodig heeft. De NavMeshAgent heeft een eigen ingebouwde pathfinder wat scheelt met extra werk. de manier van deze AI is dat het ook makkelijk is voor het terrein die je kan baken waardoor de ai weet dat het zijn grond is waar hij op staat en automatisch wordt gezien waar de enemy of de friendly bots weten waar ze wel en niet kunnen lopen. Deze manier is ook universeel als het gaat voor de enemies en friendly's het is makkelijker te implementeren en je kan het gemakelijk uitbreiden om de AI slimmer en beter te maken dan als je kijkt naar de AI planner. Functioneel gezien is NavMeshAgent veel meer efficiënter dan de AI planner.

