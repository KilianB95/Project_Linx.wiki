== Comments ==
* Het is belangrijk om comments bij je code te hebben. Er hoeven geen comments naast variabelen, tenzij het echt nodig is. Let erop dat de comments kort maar krachtig zijn.
** Voor comments van 4 of meer regels, gebruik /* */ in plaats van meerdere //
* Als je functie enorm abstract is en meer uitleg nodig heeft, gebruik dan de [https://learn.microsoft.com/en-us/previous-versions/visualstudio/visual-studio-2010/b2s063f7(v=vs.100) XML-documentatie].

== Variabelen/functies ==
* Een lage streep moet voor variabelen die niet in functies gedeclareerd zijn.
* Alle niet-tijdelijke variabelen moeten bovenaan het document gedeclareerd worden.
** (code snippet van tijdelijke en niet-tijdelijke variabelen toevoegen)

* Tenzij het absoluut nodig is, moet alles private gezet worden (variabelen, functies etc.). Als er iets in de inspector nodig is, dan moet [SerializeField] gebruikt worden. Als je de variabelen aanpasbaar wilt maken in andere scripts, of als je toegang tot variabelen wilt hebben in andere scripts, maak dan een getter/setter aan.
** Als je iets public zet, licht het dan toe in het technisch ontwerp, behalve als dit getter/setters zijn.

* Meerdere variabelen die voor dezelfde mechanic worden gebruikt, zoals een boolean, een int en een string die worden gebruikt voor springen, moeten bij elkaar worden gezet.
** Declareer deze variabelen met een regel tussen de rest van de variabelen.
** (code snippet toevoegen)

* camelCase op variabelen (eerste letter niet een hoofdletter, andere woorden daarna wel). Bijvoorbeeld: jumpTimer en níét JumpTimer
* PascalCase op functies (eerste letter met een hoofdletter). Bijvoorbeeld: DoubleJump() en níét doubleJump()
* If-statements met maar 1 lijn, zonder accolades ( {} ). If-statement met meerdere lijnen wél met accolades.
** (code snippet toevoegen)

* Wanneer mogelijk, gebruik een [https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/conditional-operator ternary operator] in plaats van een if-else statement.

[[https://github.com/KilianB95/Project_VooDoo_/assets/43441605/b58b7fd6-5fc8-4637-bea2-e93a9a5c1ec4.png]]
[[https://github.com/KilianB95/Project_VooDoo_/assets/43441605/603fcf49-6a25-4364-b2e2-aa3109d00954.png]]

== Overig ==
* De gebruikte Unity versie is versie 2022.3.10f1.