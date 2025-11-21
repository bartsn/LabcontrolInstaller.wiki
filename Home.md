# Welcome to the LabcontrolInstaller wiki!

Deze wiki hoort bij de ontwikkeling van de installer software voor Labcontrol. Het doel van een installer is het bieden van een eenvoudige manier om de benodigde Windows softwarepaketten en alle Python scripts op een willekeurige Windows 11 machine te krijgen.

## Reden ontwikkeling
De Labcontrol is bedacht als tool die studenten Elektrotechniek kan ondersteunen met hun "labwerk" tijdens de studie. Tijdens de gehele opleiding, moeten studenten regelmatige taken moeten uitvoeren in één van de laboratoria van Elektrotechniek. Daarbij is nooit gedacht aan de noodzaak van een installer. Diverse pogingen om studenten handmatig zowel de benodigde Windows softwarepakketten te laten installeren, als de juiste Python code en pakketten te verzamelen en in de juiste map op een Windows 11 computer te zetten, zijn nogal mislukt. De handleiding wordt snel te lang voor de hedendaagse student, waardoor er stappen in het installatieproces niet goed worden uitgevoerd. Enorm geklier.

## De eerste stap: een Powershell script
Tijdens de nodige onderzoekjes en pogingen, kwam geleidelijk aan Powershell in beeld. Binnen Windows 11 kan er veel gedaan worden Powershell, vooral betreft beheer op afstand. Inmiddels is er een ruwe installerscript in Powershell ontwikkeld, waarmee de noodzakelijke Windows softwarepakketten in één keer gedownload en geïnstalleerd worden. Dat is een eerste stap, want het gebruik van een Powershell script alleen als "de installer", vereist te veel computerkennis van de student, met name werken in shells. De reden ligt in het verplicht opstarten met een Powershell commando venster die "Administrator Rights" heeft. Dan zal er in dat commando venster het juiste script in de juiste map gevonden moeten worden. Veel te lastig.

## De tweede stap: een heuse installer
ChatGPT kwam met een complete oplossing op basis van Inno Setup die niet werkte. Maar Inno Setup is wel een interessante tool om installers mee te maken. Het is open source, bestaat al geruime tijd, veel gebruikt en blijkbaar dus degelijk. De mogelijkheden zijn groot, maar dan moet je wel in Pascal programmeren. Daarom is de aanpak gekozen: 
1. Een Inno Setup installer, die een C# app en het powershell script in een tijdelijke directory op de doel computer zet. 
2. Inno Setup start de C# .Net applicatie op, die op zijn beurt
3. een zgn. "elevated" Powershell omgeving opstart, die uiteindelijk het bestaande script uitvoert.

De voordelen:
1. Maar één bestand downloaden.
2. Installer start door erop dubbel te klikken. Geen geklooi met het intypen van commando's in een shell.
Het concept is getest en werkt. 

## Doel van deze wiki
Deze wiki bevat alle referenties, ideeën, kladjes en ervaringen omtrent de ontwikkeling van de installer