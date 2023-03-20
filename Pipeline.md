# Pipeline

## Art
Voor de ontwikkeling van so called “art” onderdelen word de volgende pipeline aangehouden voor het aanmaken en het toevoegen 

#### Onderdelen:
<ol>
<li>3D-modellen, inclusief alle bijbehorende componenten, zoals textures, animaties en andere elementen</li>
<li>2D sprites, bestaande uit alle 2D-elementen, zoals textures, characters, sprites, en animaties in sprite-sheet formaat.</li>
<li>Effecten, waaronder alle soorten effecten, zoals particle systems, SFX en shaders.</li>
</ol>

#### Volgorde:
<ol>
<li>
De artiest bekijkt de trello om te kijken wat er gemaakt moet worden en kiest vervolgens in welke volgorde het gemaakt word in general word de volgende software en order aangehouden maar kan anders indien nodig.
<ul>
<li>3D Modellen

<ul>
<li>Model: Blender</li>
<li>Rig: Blender</li>
<li>Animaties: Blender</li>
<li>Textures: Substance painter</li>
</ul>

</li>
<li>2D sprites
<ul>
<li>Sprite: ClipStudio</li>
<li>Animaties: ClipStudio alternative adobe animate</li>
<li>indien mogelijk spritesheet maken van alle sprites</li>
</ul>
</li>
<li>Effecten
<ul>
<li>Shader: Unity ShaderGraph or Unity Amplify</li>
<li>Particles: Unity particle system</li>
</ul>
</li>
</ul>

</li>

<li>De artiest bepaald in welke volgorde het gemaakt moet worden in general word de volgende volgorde gebruikt: 

<ul>
<li>3D Modellen

<ul>
<li>Model</li>
<li>uv</li>
<li>rig</li>
<li>weightpaint</li>
<li>texture</li>
<li>animate</li>
</ul>

</li>
<li>2D sprites
<ul>
<li>Sprite</li>
<li>Spritesheet (voor animatie)</li>
</ul>
</li>
<li>Effecten
<ul>
<li>Sprite</li>
<li>Spritesheet (voor animatie)</li>
</ul>
</li>
</ul>

</li>

<li>De artiest maakt de art in de bedachte of general volgorde en indien nodig stuurt deze individual door, zodat het mogelijk als placeholder kan worden gebruikt door de andere developers. ook is er mogelijkheid voor feedback indien dat er is.</li>

<li>Nadat de art klaar is, kan er een branch worden aangemaakt op GitHub. Hierbij wordt de gitflow-methode aangehouden en wordt de art toegevoegd. Als de artiest weet hoe, kan de art ook meteen in de game scene worden verwerkt. Anders wordt het later gedaan door iemand met ervaring. Als het kleine bestanden zijn, kan het rechtstreeks naar een andere ontwikkelaar worden gestuurd en kan het direct in de feature branch worden gebruikt.</li>

<li>Ongeacht of de art al in de game verwerkt zit of alleen in de game folders, kan er een pull request worden aangemaakt om het naar de develop branch te mergen. Iemand met ervaring kan later een branch maken om het toe te voegen aan de game als dat nog niet is gebeurd of als het niet is gelukt.</li>

<li>De pull request wordt gecontroleerd in een review, waarbij het volgende wordt gecheckt:
<ul>
<li>Past de art bij de rest van de game?</li>
<li>Is de grootte van de art-bestanden niet onnodig groot?</li>
<li>Is de naamgevingsconventie van de art correct? (kan gevonden worden in de naming conventie wiki)</li>
<li>Is de art op de juiste plek in de mappenstructuur geplaatst? (kan gevonden worden in de naming conventie wiki)</li>
<li>Is de art compleet? Kan het worden gebruikt of ontbreekt er iets cruciaals?</li>
<li>Werkt de transparantie indien aanwezig</li>
<li>Is de file type correct (3d model: fbx) (sprite / texture: png)</li>
</ul>
</li>

<li>Als de pull request is goedgekeurd, kan het worden gemerged naar de ontwikkelomgeving door iemand met ervaring om merge-fouten te voorkomen. Als de pull request niet is goedgekeurd, moet de gegeven feedback worden verwerkt of met overleg worden genegeerd. Vervolgens moet de art worden gepusht en gecontroleerd en worden de stappen herhaald.</li>
</ol>
	
```mermaid
sequenceDiagram
    actor Artiest
    actor Programmeurs

    Artiest->>+Artiest: Bepaalt wat en hoe iets gemaakt moet worden
    Artiest->>+Programmeurs: Stuurt art per onderdeel door
    Programmeurs->>+Artiest: Implementeert placeholder en geeft feedback
    Artiest->>+Artiest: Verwerkt feedback
    Artiest->>+Artiest: Voegt art in game scene in om te testen (optioneel)
    Artiest->>+Artiest: Voegt art toe aan branch
    Artiest->>+Programmeurs: Maakt pull request aan
    Programmeurs->>Artiest: Controleerd art
    alt Controles succesvol?
      Programmeurs->>Programmeurs: Samenvoegen met develop branch
    else Controles niet succesvol
      Artiest->>Artiest: Maakt aanpassingen
      Artiest->>Artiest: herhaalt controle 
    end
```

## Scripts
Voor de ontwikkeling van de volgende onderdelen wordt de volgende pipeline gebruikt. Alles na punt 4 is echter alleen van toepassing op het samenvoegen naar de 'develop' branch. De 'develop' branch mag worden samengevoegd met alle andere branches, maar alle andere branches mogen niet worden samengevoegd met andere branches of subbranches krijgen.

#### Onderdelen:

<ol>
 <li>User Interface (UI): Dit omvat alle aspecten van de interface waarmee de gebruiker interactie heeft, zoals menu's, knoppen, lay-outs, tekst en feedback voor acties.</li>

 <li>Game Mechanics: Dit omvat alle regels, systemen en mechanismen die de gameplay definiëren, zoals beweging, physics, AI, score tracking en progressie, sound player.</li>

 <li>Tools: zijn programma's of hulpmiddelen die gebruikt worden om het spel te maken of aan te passen. Dit omvat bijvoorbeeld route- en kaartmakers, scriptingtools, texture en model editors, enzovoort.</li>
</ol>

#### Volgorde: 

<ol>
<li>De programmeur stelt vast welke onderdelen er gemaakt moeten worden door te kijken naar de verschillende ToDo's op de Trello en splitst deze op in afzonderlijke componenten. Dit wordt gedaan om de pull-request relatief klein te houden en om beter na te denken over het single responsibility principle. Indien nodig kan er overleg plaatsvinden over het opsplitsen van de componenten.</li>

<li>De programmeur bepaalt de volgorde waarin de onderdelen worden gemaakt, rekening houdend met scriptverbindingen. Een voorbeeld hiervan kan zijn (als de mapDrawer de locatie van de user nodig heeft schrijf je dus eerst de gps components)</li>

<li>De programmeur schrijft elk onderdeel afzonderlijk. Deze onderdelen worden geschreven in Jetbrains Rider.
Zodra een onderdeel klaar is, wordt er een pull-request van gemaakt. Dit wordt gecontroleerd door een andere programmeur die er niet of het minst aan heeft gewerkt. Er wordt gekeken naar de volgende onderdelen:
<ul>
<li>Conventies voor benaming</li>
<li>Leesbaarheid</li>
<li>Single responsibility</li>
</ul>
</li>

<li>Zodra alles is gecontroleerd, wordt de pull-request goedgekeurd of worden er wijzigingen aangevraagd die moeten worden aangebracht voordat het kan worden goedgekeurd.</li>

<li>Als de pull-request is goedgekeurd, kan deze worden samengevoegd met de develop branch. Als de request niet is goedgekeurd, wordt het proces vanaf stap 4 herhaald nadat de wijzigingen zijn aangebracht.</li>
</ol>

```mermaid
sequenceDiagram
  actor Programmeur
  actor AndereProgrammeur
  Programmeur->>Programmeur: Stel onderdelen vast
  Programmeur->>Programmeur: Split op in componenten
  Programmeur->>Programmeur: Bepaal de volgorde
  Programmeur->>Programmeur: Schrijf elk onderdeel afzonderlijk
  Programmeur->>Programmeur: Maak pull-request
  AndereProgrammeur->>Programmeur: Controlleerd code
  alt Controles succesvol?
    Programmeur->>Programmeur: Samenvoegen met develop branch
  else Controles niet succesvol
    Programmeur->>Programmeur: Maak aanpassingen
    AndereProgrammeur->>Programmeur: herhaal controle 
  end
```

## Sound & Audio

#### Onderdelen

<ol>

<li>Environment: Dit omvat passende omgevingsgeluiden, zoals bijvoorbeeld stadsgeluiden, natuurlijke omgevingsgeluiden (bijvoorbeeld vogelgezang, waterstromen, regen), machinegeluiden, weersomstandigheden (bijvoorbeeld onweer), enzovoort. </li>

<li>Interactie: Dit omvat gepaste interactiegeluiden voor bijvoorbeeld het oppakken van voorwerpen, schieten, het openen en sluiten van deuren, voetstappen, enzovoort.</li>

<li>Interface UI: Dit omvat passende interfacegeluiden zoals bijvoorbeeld het klikken op knoppen, het selecteren van items, notificatiegeluiden, enzovoort.</li>

</ol>

#### Volgorde: 

<ol>

<li>Kijk naar de Trello om te zien welke feature welke audio nodig heeft.</li>

<li>Verkrijg de audio doormiddel van online clips op te zoeken of maak deze zelf met een microfoon in een stille ruimte om zo zuiver mogelijke audio te krijgen.</li>

<li>Tweak de audio op volume, pitch (bijvoorbeeld: toonhoogte), en andere relevante parameters. En zo nodig audio clips splitst. Deze dingen worden gedaan in het programma Audacity</li>

<li>Voeg de audio toe aan Unity en link het aan de juiste componenten.</li>

<li>Maak een pull request om het naar de 'develop' branch te sturen. </li>

<li>Controleer de pull request, waarbij het volgende wordt gecontroleerd:
<ul>
<li>Klinkt de audio goed? en hoe is de samenhang met andere audio.</li>
<li>Wordt de audio op passende wijze weergegeven, afhankelijk van het type geluid en de context waarin het wordt gebruikt, en is de balans tussen verschillende geluiden binnen de game evenwichtig?</li>
<li>Grootte van de audio (geen exact getal, maar controleer of het niet onnodig groot is)</li>
<li>Zijn de verwijzingen naar de componenten correct?</li>
<li>Mocht de audio tekst bevatten klopt de tekst en past de tekst bij de rest van de game / app</li>
<li>Controleer of de audio aan de naming convention voldoet</li>
</ul>
hierbij is het belangerijk om te weten dat connecties tussen componenten, file size en andere dingen gericht op hardware of code door een programmeur of iemand met ervaring word gecontrolleerd. Daar in tegen kan het geluid van de audio door iedereen worden gecontroleerd zolang die persoon niet toondoof is. 
</li>

<li>Als de pull request is goedgekeurd, kan deze worden gemerged met de 'develop' branch. Als de pull request niet wordt goedgekeurd, dienen de gegeven feedbackpunten te worden verwerkt en moet de 'controleprocedure' opnieuw worden uitgevoerd.</li>

</ol>

```mermaid
sequenceDiagram
  actor Developer
  actor Reviewer
  
  Developer->>+Developer: Stel vast welke audio je nodig hebt
  Developer->>+Developer: Verkrijg of creëer de audio.
  Developer->>+Developer: Tweak de audio op volume, pitch en andere relevante parameters.
  Developer->>+Developer: Voeg de audio toe aan Unity en link het aan de juiste componenten.
  Developer->>+Reviewer: Maak een pull request om het naar de 'develop' branch te sturen.
  Reviewer->>+Reviewer: Controleer de pull request.
  Reviewer->>-Developer: Keurt de pull request goed of vraagt om wijzigingen.
alt Controles succesvol?
    Reviewer->>Developer: Samenvoegen met develop branch
  else Controles niet succesvol
    Developer->>Developer: Maak aanpassingen
    Developer->>Reviewer: Vraag controle aan
    Reviewer->>Developer:  controlleer opnieuw. 
  end

```
