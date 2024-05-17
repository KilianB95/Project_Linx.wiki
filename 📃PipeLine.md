## Pipeline

In de pipeline worden de developer workflow en asset workflow vastgelegd, dit houd in hoe we te werk gaan met features of art en hoe dit word nagekeken door de lead artist/developer of iemand anders van het team.

### Lead Developers en Artist

Lead Developer: Kilian

Lead Artists: Anas, Lisa

## Software in gebruik
1. Visual Studio 2022
2. Unity versie 2022.3.10f
3. Github Desktop
4. Blender
5. Adobe PhotoShop

## Development werkproces

### Feature/art Research:
Dev: 
1. Er word technisch onderzoek gedaan over hoe de feature werkt en hoe de feature gebruikt gaat worden in het project.
2. Het technisch onderzoek word vastgelegd in het technisch ontwerp en word geleverd op de Github.

Art:
1. Voor art word er research gedaan welk kleurenthema bij de gamegenre past.
2. De resultaten van de research word dan in de style guide geïmplementeerd.

### Git branch en unity scene:
1. Via Github Desktop wordt er een nieuwe branch aangemaakt dat overerft van de `Prototype` branch.
2. De benaming van de branch is als volgt: voor development is het `Feature_NaamVanFeature`, voor art is het: `Art_NaamVanArt`, voor de usertest feedback is het `Feedback_naamvanfeedbackfeature`.
3. In Unity wordt een Scene gemaakt in de scene folder of een subfolder in de scene folder.
4. De benaming van de scene wordt hetzelfde als de branch waar in gewerkt word.

### Git commit/push:
1. Als er een commit word gemaakt in Github Desktop leg je in de summary van de commit in steekwoorden uit wat je gedaan hebt.
2. Indien nodig, zet je een kleine beschrijving van wat je hebt gedaan in de description van de commit.
3. Als de summary en description zijn ingevuld kan je het committen en pushen naar origin.
4. Aan het einde van de dag commit en push je alle veranderingen, ook al zijn ze niet af.

### pull request: 
Dev:
1. De code word nagekeken of er aan de code conventions is gehouden.
2. Er word gekeken of de scripts de juiste benamingen hebben.
3. Als een review word gedaan, worden comments gebruikt voor feedback en goedkeuring van de pull request.

Art:
1. Voor art word er nagekeken of assets, animaties ect... goed geïmplementeerd worden in unity en of de benamingen van art, models, animaties en vfx kloppen en dat ze in de juiste folders staan.
2. Er word nagekeken of de model in de juiste bestandstype is geëxporteerd.

### Mergen:
1. Wanneer een feature af is en de pull request is goedgekeurd dan word het gelijk geïntegreerd in het prototype.
2. Als er tijdens het mergen of het implementeren er merge errors of bugs in zitten, ga dan met de lead dev zitten.

## Assets

### Models:

1. de model worden in blender gemodeld.
2. grote models zijn min 2000 en max 5000 polys.
3. medium models zijn min 900 en max 2000 polys.
4. kleine models zijn min 250 en max 500 polys.
5. De models worden geëxport in de .fbx bestand.
6. de models worden in unity geplaatst en dan gepushed in github.

### export regels:
1. Nakijken of de origin van de model goed staat.
2. Nakijken of de pivot en coordinaten gereset zijn.
3. Nakijken of alles de goede benaming heeft.
4. Nakijken of de export settings in blender goed staan.

### Textures:
1. de textures zijn de format 2000 X 2000
2. de texture worden geëxport in een .png bestand
3. de models worden in unity geplaatst en dan gepushed in github.

### Animaties:
1. de models worden in blender geanimeert.
2. de animatie word in github gepushed samen met de model als een .fbx bestand.

### UI:
1. de UI assets worden in photoshop gemaakt.
2. de maximale grote van de UI assets woord 900 X 500 pixels.
3.  de assets worden geëxport als een .png bestand
4. de assets worden geplaatst in unity en worden dan in 2D sprites van gemaakt en daarna gepushed naar github.