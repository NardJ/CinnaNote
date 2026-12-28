CinnaNote

Markdown-notities en afvinkbare taken op je Cinnamon-bureaublad.

Klik op een vakje om een taak af te vinken. Klik op de tekst om de Markdown te bewerken. Elk briefje heeft zijn eigen opmaak en een lokaal .md-bestand dat je ook in een andere teksteditor kunt openen.

Compacte takenlijst	Donker briefje met schuifbalk
Image not found: /home/nard/Downloads/voorbeelden/compact.png — “Lichtgeel briefje met taken voor vandaag en morgen”	Image not found: /home/nard/Downloads/voorbeelden/dark.png — “Donker briefje met een citaat, drie taken en een schuifbalk”
Voorbeelden gerenderd met Pango en Cairo. Het uiterlijk hangt af van je lettertype en schermschaal.

Installeren · Eerste notitie · Instellingen · Bijwerken · Herstellen

Installeren

CinnaNote 1.4 is gemaakt voor Linux Mint met Cinnamon 6.x. De editor gebruikt Python 3, PyGObject en GTK 3. Het installatiescript controleert of die onderdelen aanwezig zijn.

Kies op GitHub Code → Download ZIP en pak het archief uit.
Open de map met install.sh in een terminal.
Voer het volgende commando uit als gewone gebruiker, zonder sudo.
bash install.sh
Open Systeeminstellingen → Desklets → Beheren, selecteer CinnaNote en klik op +. Herhaal deze stap voor elk extra briefje.
Zie je CinnaNote nog niet? Sluit het instellingenvenster en open het opnieuw. Meld je zo nodig een keer af en weer aan.

Eerste notitie

Klik op Klik om te schrijven… en plak dit voorbeeld in de editor.

# Vandaag
- [ ] **Bellen** over de afspraak
- [x] Planten water geven
- [ ] Boodschappen doen

## Morgen
- [ ] Foto’s uitzoeken

> Neem de fietssleutel mee.
Kies Opslaan om terug te gaan naar het bureaublad. Je kunt nu op een vakje klikken om de taakstatus direct in het bestand op te slaan. Sleep aan de binnenmarge om het briefje te verplaatsen.

Markdown en sneltoetsen
Instellingen

Klik met rechts op een briefje en kies Configureren. Elk briefje heeft eigen instellingen.

Tabblad	Wat kun je aanpassen?
Notitie	Breedte, automatische of vaste hoogte, regelafbreking, scrollgedrag, alleen-lezen en doorstrepen van voltooide taken
Papier	Achtergrond, rand, hoekafronding en binnenmarges per zijde
Tekst	Lettertype, grootte, tekstkleur, taakaccenten, regelafstand en tekstschaduw
Alleen tekst op je achtergrond? Zet de papiertransparantie op 100% en de randdikte op 0 px. Papier, rand en tekst hebben elk hun eigen transparantie. Een kleine tekstschaduw kan de letters op een drukke achtergrond leesbaar houden.

Automatische hoogte

Zet Notitie → Afmetingen → Automatische hoogte aan om het briefje met de inhoud te laten meegroeien en krimpen. Versie 1.4 meet de getekende letters, afgebroken regels, taakvakjes en schaduw en voegt je boven- en ondermarge toe. Lege regels aan het begin en einde blijven in het bestand bewaard en tellen niet mee voor de hoogte.

Vaste hoogte	Automatische hoogte
Image not found: /home/nard/Downloads/voorbeelden/fixed.png — “Een taak die bij vaste hoogte gedeeltelijk zichtbaar is”	Image not found: /home/nard/Downloads/voorbeelden/auto.png — “Dezelfde notitie met alle regels en taakvakjes in beeld”
Schakel automatische hoogte uit om je eerder gekozen vaste hoogte weer te gebruiken. Bij een notitie die hoger is dan het scherm blijft scrollen mogelijk.

Zo maak je de compacte takenlijst uit het voorbeeld
Vijf manieren om te scrollen
Bijwerken

[!IMPORTANT] Sla open wijzigingen op en laat je bestaande briefjes op het bureaublad staan. Als je een briefje verwijdert en opnieuw toevoegt, kan Cinnamon het een nieuw nummer geven. De opmaak is gekoppeld aan dat nummer.

Sluit de editor en het instellingenvenster.
Pak de nieuwe versie uit en voer in de nieuwe map bash install.sh uit.
Meld je één keer af en weer aan om de bijgewerkte code te laden.
Het script maakt vóór de update een lokale back-up van de aanwezige notities, bestandskoppelingen, instellingen en programmabestanden. Het controleert de gekopieerde notities en toont het back-uppad in de terminal.

Herstellen

Is na een update een ander briefje zichtbaar? Klik met rechts op het briefje en kies Notitie openen of herstellen…. Zoek de eerste regel van je tekst en controleer de wijzigingsdatum.

Kies Openen om een bestaande notitie aan dit briefje te koppelen.
Kies Herstel als kopie om een back-up in een nieuw bewerkbaar bestand te openen. De huidige tekst en de back-up blijven bewaard.
Deze acties herstellen de inhoud. Bij een nieuw Cinnamon-nummer worden de opmaakinstellingen van het vorige nummer niet automatisch overgenomen.

Lokale bestanden

Met Rechtermuisknop → Map met notities openen ga je direct naar je gegevens. De standaardlocatie is ~/.local/share/cinnanote/. Als XDG_DATA_HOME is ingesteld, gebruikt CinnaNote $XDG_DATA_HOME/cinnanote/.

Bestand of map	Inhoud
notitie-*.md	Tekst en afvinkstatus in UTF-8
koppelingen/	Het gekozen bestand per briefje
backups/	Lokale reservekopieën per update
Bij wijzigingen vanuit een andere editor leest CinnaNote het opgeslagen bestand opnieuw. Als je tegelijk in twee editors schrijft, voorkomt een versiecontrole dat je ongemerkt een nieuwere wijziging overschrijft.

Verwijderen

Haal de briefjes van het bureaublad en verwijder de programmamap ~/.local/share/cinnamon/desklets/cinnanote@nard/. Bij een eigen XDG_DATA_HOME vind je de programmamap onder $XDG_DATA_HOME/cinnamon/desklets/. Je notities en back-ups staan apart en blijven bewaard.

Ontwikkeling en tests

De desklet gebruikt Cinnamon JavaScript, Pango en Cairo. De Python-onderdelen verzorgen de GTK-editor, bestandskoppelingen en herstel. Node.js is alleen nodig voor de JavaScript-tests.

Voer de tests uit vanuit de hoofdmap van het project.

node tests/check.js
node tests/desktop.js
/usr/bin/python3 -B tests/check.py
/usr/bin/python3 -B tests/storage_test.py
De tests controleren onder meer Markdown, taakvakjes, hoogteberekening, bestandsopslag en herstel. De desktoptest simuleert Cinnamon. De volledige integratie met een actieve Cinnamon-sessie is nog niet geverifieerd.

CinnaNote is bedoeld voor korte notities van maximaal 256 KiB, 2.500 regels en 8.192 UTF-16-code-eenheden per regel.
