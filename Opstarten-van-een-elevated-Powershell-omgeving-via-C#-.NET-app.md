## Doel
Zorgen dat er een elevated powershell omgeving wordt opgestart. De ontwikkeling is begonnen met aanmaken een C# Console App met de bedoeling deze om te werken naar een Winforms C# applicatie.

# Een C# console applicatie.
Het enige de console applicatie doet is het opstarten van een elevated proces waarin een Powershell omgeving het installatie script kan uitvoeren.
Tijdens testen op andere computer is gebleken dat de doelmachine de juiste ondersteunde .NET omgeving nodig heeft. 

## Welke dotnet omgeving heeft de doelmachine.
Uit een kort onderzoek op Internet is gebleken dat je voor applicaties op alleen Windows machine waarschijnlijk het beste af bent met een .NET Framework, i.p.v. de .HET core platform. De detectie of en zo welke .NET versie een Windows computer heeft, schijnt nog niet zo makkelijk te zijn. Gelukkig zijn er twee tooltjes via Github verkrijgbaar

1. https://github.com/EliteLoser/DotNetVersionLister
2. https://github.com/jmalarcon/DotNetVersions

## Reden
1. Opleuken van de command shell interface, met iets dat er wat acceptabeler eruit ziet.
2. Proberen om printout van het script door te sturen naar een textbox
3. Interface maken om foutmeldingen vanuit het script te verwerken en overeenkomstig te reageren.

## Voorbeeld
Op deze [pagina](https://learn.microsoft.com/en-us/answers/questions/294005/how-to-call-a-powershell-script-from-resources-on) staat een stukje code waarmee een powershell script gestart kan worden na drukken op een knop.

## Nuget acties benodigd
Kopiëren en plakken van de code in een C# winforms project werkt niet. De include "using System.Management.Automation;" wordt niet herkent.

### Poging 1
Intypen van "Nuget System.Management.Automation" levert deze [link](https://www.nuget.org/packages/system.management.automation/) op. Kies in deze pagina voor de PMC tab en kopieer de instructie. Vervolgens plakken in de Nuget console in Visual Studio, zoals hieronder is aangegeven.
<img width="731" height="600" alt="afbeelding" src="https://github.com/user-attachments/assets/61ff3982-1b3d-40aa-93af-8183d0a1d3ce" />

<img width="970" height="260" alt="afbeelding" src="https://github.com/user-attachments/assets/5c36c882-7a75-4856-a90d-86faf9cc16c8" />
Helaas is dat niet afdoende. Visual Studio 2026 herkent de code nog steeds niet.

### Poging 2
Geheel op de gok heb ik "nuget System.Management" maar ingetikt. Overeenkomstige nuget commando gevonden en ingetypt. Weer niet het gewenste resultaat.

### Poging 3
Zoeken op "use System.Management.Automation in C# winforms" leverde onder andere deze [link](https://stackoverflow.com/questions/66607550/system-management-automation-is-incompatible-with-net-core-3-1) op. Op deze pagina staat dat System.Management.Automation package niet bedoeld is om direct gebruikt te worden, waarbij er verwezen wordt naar de [Microsoft.PowerShell.SDK](https://www.nuget.org/packages/Microsoft.PowerShell.SDK/) package en naar een [pagina](https://stackoverflow.com/a/58211901/45375) met meer uitleg over alle opties die wel zouden moeten werken.
Achtereenvolgens de volgende twee Nuget pakketten toegevoegd:
1. NuGet\Install-Package Microsoft.PowerShell.SDK -Version 7.5.4
2. NuGet\Install-Package PowerShellStandard.Library -Version 5.1.1
Pas met de laatste gingen de rode kriebels onder using instructies weg. 

Denkende dat het zo gefikst was, scroll ik naar beneden, waar helaas nieuwe rode kleurtjes ontstonden. Jammer!

## Interessante opties die misschien gaan werken
Een makkie oplossing zal er waarschijnlijk niet zijn, dus maar weer verder zoeken. Het lijkt alsof Microsoft nog steeds bezig is de interface van de Powershell.sdk te herzien, waardoor er veel verschillende voorbeelden van het zou moeten werken rondzwerven op Internet.

### Een eerste optie: werken met Runspace en Pipelines.
De zoektocht is gestart op basis van de code waarbij er een zgn. Pipeline gemaakt, want dat zorgde voor de rode kleur. Na wat zoeken en wat door klikken, ben ik via de zoektekst "powershell sdk pipeline C# example", ben ik uiteindelijk op de volgende de [pagina](https://learn.microsoft.com/en-us/powershell/scripting/developer/windows-powershell-reference?view=powershell-7.5) uitgekomen. Deze pagina bevat een link naar de [runspaces](https://learn.microsoft.com/en-us/powershell/scripting/developer/hosting/creating-runspaces?view=powershell-7.5) uitleg en die info levert nieuwe aanknopingspunten. Code van een paar jaar geleden ziet er daar toch wel heel anders uit. Microsoft heeft de interface flink zitten aanpassen. De info waar verder naar gekeken wordt staat op:
1. [Creating an InitialSessionState](https://learn.microsoft.com/en-us/powershell/scripting/developer/hosting/creating-an-initialsessionstate?view=powershell-7.5)
2. [Creating a constrained runspace](https://learn.microsoft.com/en-us/powershell/scripting/developer/hosting/creating-a-constrained-runspace?view=powershell-7.5)
3. [Creating multiple runspaces](https://learn.microsoft.com/en-us/powershell/scripting/developer/hosting/creating-multiple-runspaces?view=powershell-7.5)

### Een Runspace i.c.m. Administrator rights.
Er is in een C# winforms app testen gedaan met bovenstaande links. Die geeft iets van output d.m.v het toevoegen van een Get-Parameter cmdlet aan de powershell omgeving en de output daarvan terug te sturen. Zeer waarschijnlijk wordt de powershell omgeving niet in administrator mode uitgevoerd.
Dat lijkt wel te kunnen en wel via een addScript optie. Zie deze [link](https://learn.microsoft.com/en-us/answers/questions/1193329/how-to-run-powershell-with-admin-right)






