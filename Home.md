# Welcome to the LabcontrolInstaller wiki!

Deze wiki bevat alle referenties, ideeën, kladjes en ervaringen omtrent de ontwikkeling van een installer voor Labcontrol. Het doel: een eenvoudige manier bieden om alle benodigde software op de juiste manier op een willekeurige Windows 11 machine te krijgen.

## Stap 0 en de reden voor ontwikkeling installer: een uitgeschreven stappenplan in Word
De Labcontrol is bedacht als tool die studenten Elektrotechniek kan ondersteunen met hun "labwerk" tijdens de studie. Tijdens de gehele opleiding, moeten studenten regelmatige taken moeten uitvoeren in één van de laboratoria van Elektrotechniek. Daarbij is nooit gedacht aan de noodzaak van een installer. Diverse pogingen om studenten handmatig de benodigde software te laten installeren, zijn nogal mislukt. Het probleem de stappen beschreven in de handleiding worden niet exact opgevolgd, waardoor het geheel niet goed werkt, bijvoorbeeld omdat er in het installatie pad een spatie voorkomt. Iets waar je pas later achterkomt. Een geschreven handleiding = Enorm geklier.

## Stap 1: Powershell script
Tijdens de nodige onderzoekjes en pogingen, kwam geleidelijk aan Powershell in beeld, naast het vertrouwde (DOS) batch bestand. Gedurende ontwikkeling van een script heb ik links en rechts gelezen dat de DOS batch file (*.bat) geen lang leven meer heeft.  Daarnaast bleek dat er binnen Windows 11 veel met Powershell gedaan kan worden , vooral beheer op afstand. Inmiddels is er een ruwe installerscript in Powershell ontwikkeld, waarmee de noodzakelijke softwarepakketten in één keer gedownload en geïnstalleerd worden. Dat is een eerste stap, want het gebruik van een Powershell script alleen als "de installer", vereist te veel computerkennis van de student, met name werken in shells. De reden ligt in het verplicht opstarten met een Powershell commando venster die "Administrator Rights" heeft. Zoiets opstarten is voor veel Elektrotechniek studenten veel te lastig. Dan C# maar proberen.

## De tweede stap: een heuse installer
ChatGPT kwam met een complete oplossing op basis van Inno Setup. Die bleek niet te werkten. Inno Setup is echter wel degelijk interessante tool om installers mee te maken. Het is open source, bestaat al geruime tijd, wordt veel gebruikt en daarmee bewezen degelijk. De mogelijkheden zijn groot, maar dan moet je wel in Pascal programmeren. Uiteindelijk is de volgende aanpak ontstaan:
1. Een Inno Setup installer, die een C# app en het powershell script in een tijdelijke directory op de doel computer zet. 
2. Inno Setup start de C# .Net applicatie op, die op zijn beurt
3. een zgn. "elevated" Powershell omgeving opstart, die het hierboven beschreven powershell script uitvoert.
Een belangrijk verschil tussen stap o en stap 2 is het gebruik van WinPyton. Installatie van WinPython is heel eenvoudig en vereist geen administrator rechten.
De voordelen:
1. Maar één bestand downloaden.
2. Installer start door erop dubbel te klikken. Geen geklooi met het intypen van commando's in een shell.
De nadelen:
1. De installer is niet digitaal ondertekend. Gevolg: de browser zal bij downloaden aangeven dat de software mogelijk onveilig is. Dat lijkt niet bij elke browser het geval te zijn. Indien de browser weigert: rename het 'tijdelijke' bestaat naar 'setup.exe' dan is er een goede kans dat de installer toch kan worden gestart. (blokkering wel even opheffen)
2. Het blijkt dat je wel de goede .NET framework of ontwikkelomgeving (.NET core) nodig hebt om de C# consoleapp uit te voeren. 
TODO:
1. digitale ondertekening
2. Een detectie of .NET geïnstalleerd is en zo ja, welke. Eventueel downloaden en installeren van .NET

# Een Alternatieve aanpak
Het voordeel van WinPython: een simpele installatie die neerkomt op het uitpakken van alle bestanden in de gewenste doelmap. Geen Admin nodig, want geen wijzigingen in de registry van Windows. En de-installatie is net zo eenvoudig: map verwijderen. In de loop van de tijd heb ik ontdekt dat je binnen jupyter notebooks command line-achtige commando's kunt uitvoeren. Sinds kort ben ik er achter dat WinPython ook GitPython standaard aan boord heeft. Dat alles bij elkaar genomen is genoeg om installatie op een compleet andere manier uit te voeren.
1. De student download WinPython, bij voorkeur een slim versie en deblokkeert de self-extractor.
2. De student voert de self-extractor uit. Keuze van de locatie en naam van doelmap is aan de student. Dat hoeft geen probleem, zijn als er maar geen spatie in mapnaam zit. De .dot versie (compacter, minder pakketten aan boord) vraagt wel om invoer doelmap.
3. De student gaat naar de installatiemap en dubbelklikt op de jupyter notebook snelkoppeling.
4. De student download een Jupyter Notebook bestand en voert die uit.
5. Het notebook bestand voert de volgende zaken uit.
a. Klonen van de labcontrol repository
b. Het uitpakken en uitvoeren van de RS VISA installer
c. Met pip install installeren van alle benodigde pakketten.

Dit lijkt mij eigenlijk de eenvoudigste manier, omdat studenten dan direct werken met de doeltool.

# Dus toch maar .bat gebruiken.
Bovenstaande opties heb ik allemaal geprobeerd, maar niet echt succesvol. Daarom met een ervaren beheer-ICT collega gesproken. Resultaat: gebruik voor jouw doeleinden gewoon de ouderwets batch file. Redenen:
1. Powershell zal altijd geklier blijven, vooral op het vlak van security. Daarnaast is de functionaliteit van powershell niet gelijk op elke Windows machine. Een en ander hangt van de Powershell omgeving die wel of niet is geupdate.
2. Een C# applicatie verergert het gedoe alleen maar, want je bent afhankelijk van .NET distributie. Dat is iets waar ik inderdaad tegenaan ben gelopen.
3. Een batch bestand is simpel, eenvoudig en omdat het zo oud is, zijn er geen hele maffe afhankelijkheden.

## De install.bat installer.
De batch file leunt op het idee om zoveel mogelijk binnen WinPython te installeren, omdat je dan gebruik maak van een Python omgeving, die veel stabieler dan een native windows omgeving. De .bat file voert de volgende taken uit:
1. Het downloaden van de installer van WinPython naar de map c:\temp. Ik heb geprobeerd hiervoor een non-Powershell commando voor te vinden, wat tot op heden nog niet iets bruikbaars heeft opgeleverd. Daarom wordt er via het batch bestand een Powershell opgestart de installer met behulp van de Start-Bits cmdlet ophaalt. Waarschijnlijk zal deze regel geweigerd worden op een andere computer, want ik heb geen policy geselecteerd.
2. Het starten van de WinPython selfextractor. Twee switches aan de command-line instructie toegevoerd: "assume yes on all questions" en "set output to root dir"
3. Het downloaden van de Jupyter notebook pagina waarmee Labcontrol geïnstalleerd wordt op de doelmachine.

Hieronder staat de batch file (install.bat):
```
@echo off
ECHO WELKOM BIJ INSTALLER labcontrol
ECHO DIT BATCH BESTAND VOERT DE VOLGENDE TAKEN UIT:
ECHO 1. DOWNLOAD SELF EXTRACTOR WINPYTHON.
ECHO 2. STARTEN VAN SELF EXTRACTOR. WINPYTHON WORDT IN EEN C:\WPy64-XXXX MAP GEZET.
ECHO 3. DOWNLOADEN VAN JUPYTER NOTEBOOK VOOR AFRONDEN INSTALLATIE.
ECHO NADAT DEZE INSTALLER IS GESTOPT, MOET U ZELF JUPYTER NOTEBOOK OPSTARTEN. DUBBELKLIKKEN OP DAARVOOR BESTEMDE .EXE IN WINPYTHON INSTALL MAP.
:: download installer winpython
Powershell.exe Start-BitsTransfer https://github.com/winpython/winpython/releases/download/17.2.20251214/WinPython64-3.13.11.0slimb4.exe c:\temp
::extract it
::start C:\temp\WinPython64-3.13.11.0slimb4.exe -y -oc:\
call C:\temp\WinPython64-3.13.11.0slimb4.exe -y -oc:\
::xcopy C:\WPy64-313110\*.* c:\labcontrol /S /E
Powershell.exe Start-BitsTransfer https://raw.githubusercontent.com/Lectoraat-DB-S/labcontrol/refs/heads/development/src/notebooks/install.ipynb C:\WPy64-313110\notebooks
```
