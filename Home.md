# Welcome to the LabcontrolInstaller wiki!

Deze wiki bevat alle referenties, ideeën, kladjes en ervaringen omtrent de ontwikkeling van een installer voor Labcontrol. Het doel: een eenvoudige manier bieden om alle benodigde software op de juiste manier op een willekeurige Windows 11 machine te krijgen.

## Stap 0 en de reden voor ontwikkeling installer: een uitgeschreven stappenplan in Word
De Labcontrol is bedacht als tool die studenten Elektrotechniek kan ondersteunen met hun "labwerk" tijdens de studie. Tijdens de gehele opleiding, moeten studenten regelmatige taken moeten uitvoeren in één van de laboratoria van Elektrotechniek. Daarbij is nooit gedacht aan de noodzaak van een installer. Diverse pogingen om studenten handmatig de benodigde software te laten installeren, zijn nogal mislukt. Het probleem de stappen beschreven in de handleiding worden niet exact opgevolgd, waardoor het geheel niet goed werkt, bijvoorbeeld omdat er in het installatie pad een spatie voorkomt. Iets waar je pas later achterkomt. Een geschreven handleiding = Enorm geklier.

## Stap 1: Powershell script
Tijdens de nodige onderzoekjes en pogingen, kwam geleidelijk aan Powershell in beeld. Binnen Windows 11 kan er veel gedaan worden Powershell, vooral betreft beheer op afstand. Inmiddels is er een ruwe installerscript in Powershell ontwikkeld, waarmee de noodzakelijke softwarepakketten in één keer gedownload en geïnstalleerd worden. Dat is een eerste stap, want het gebruik van een Powershell script alleen als "de installer", vereist te veel computerkennis van de student, met name werken in shells. De reden ligt in het verplicht opstarten met een Powershell commando venster die "Administrator Rights" heeft. Zoiets opstarten is voor veel Elektrotechniek studenten veel te lastig. Een DOS batch file (*.bat) zou misschien kunnen, maar het lijkt dat deze oeroude oplossing geen lang leven meer heeft. Dan C# maar proberen.

## De tweede stap: een heuse installer
ChatGPT kwam met een complete oplossing op basis van Inno Setup. Die bleek niet te werkten. Inno Setup is echter wel degelijk interessante tool om installers mee te maken. Het is open source, bestaat al geruime tijd, wordt veel gebruikt en daarmee bewezen degelijk. De mogelijkheden zijn groot, maar dan moet je wel in Pascal programmeren. Uiteindelijk is de volgende aanpak ontstaan:
1. Een Inno Setup installer, die een C# app en het powershell script in een tijdelijke directory op de doel computer zet. 
2. Inno Setup start de C# .Net applicatie op, die op zijn beurt
3. een zgn. "elevated" Powershell omgeving opstart, die uiteindelijk het bestaande script uitvoert.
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
Een voordeel van WinPython is installatie heel simpel is: pak de zip uit in de gewenste doelmap. Geen wijzigingen in de registry van Windows. Handig, want als je ervan af wil is het de-installatie net zo eenvoudig: map verwijderen. In de loop van de tijd heb ik ontdekt dat je binnen jupyter notebooks command line-achtige commando's kunt uitvoeren. Sinds kort ben ik er achter dat WinPython ook GitPython standaard aan boord heeft. Dat alles bij elkaar genomen is genoeg om installatie op een compleet andere manier uit te voeren.
1. De student download WinPython, bij voorkeur een slim versie en deblokkeert de self-extractor.
2. De student voert de self-extractor uit. Keuze van de locatie en naam van doelmap is aan de student. Dat hoeft geen probleem, zijn als er maar geen spatie in mapnaam zit. De .dot versie (compacter, minder pakketten aan boord) vraagt wel om invoer doelmap.
3. De student gaat naar de installatiemap en dubbelklikt op de jupyter notebook snelkoppeling.
4. De student download een Jupyter Notebook bestand en voert die uit.
5. Het notebook bestand voert de volgende zaken uit.
a. Klonen van de labcontrol repository
b. Het uitpakken en uitvoeren van de RS VISA installer
c. Met pip install installeren van alle benodigde pakketten.

Dit lijkt mij eigenlijk de eenvoudigste manier, omdat studenten dan direct werken met de doeltool.
