## Doel
het opstarten van een powershell omgeving vanuit een WinForms app, dus niet vanuit een Console App.

## Reden
1. Opleuken van de command shell interface, met iets dat er wat acceptabeler eruit ziet.
2. Proberen om printout van het script door te sturen naar een textbox
3. Interface maken om foutmeldingen vanuit het script te verwerken en overeenkomstig te reageren.

## Voorbeeld
Op deze [pagina](https://learn.microsoft.com/en-us/answers/questions/294005/how-to-call-a-powershell-script-from-resources-on) staat een stukje code waarmee een powershell script gestart kan worden na drukken op een knop.

## Nuget acties benodigd
Kopiëren en plakken van de code in een C# winforms project werkt niet. De include "using System.Management.Automation;" wordt niet herkent.

### Poging 1
Intypen van "Nuget System.Management.Automation" levert deze link op
