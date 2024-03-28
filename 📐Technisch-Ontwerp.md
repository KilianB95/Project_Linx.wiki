# Technisch Ontwerp

## Movement
Unity heeft een paar verschillende soorten inputsystemen, de onderzochte inputsystemen zijn: het [InputSystem](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.8/manual/index.html) (aparte package) en de [InputManager](https://docs.unity3d.com/Manual/class-InputManager.html).

Uiteindelijk is gekozen voor de InputManager, omdat deze makkelijker te gebruiken is dan het InputSystem. Het InputSystem is een stuk flexibeler en kan meerdere inputapparaten ondersteunen (denk aan controllers, muis en toetsenbord, etc.), maar voor een HTML5-game is dit onnodig. Het betekent ook extra scripts en een grotere bestandsgrootte, wat juist belangrijk is om kleiner te houden in een HTML5-game.

Verder wordt een [CharacterController](https://docs.unity3d.com/ScriptReference/CharacterController.html ) gebruikt. De CharacterController heeft dingen zoals een ingebouwde check of de speler op de grond staat (dit bespaart veel tijd met tags op alle objecten te zetten) en een systeem voor traptredes.

[Afbeelding van player movement script die Input Manager gebruikt]