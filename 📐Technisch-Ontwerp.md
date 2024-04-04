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