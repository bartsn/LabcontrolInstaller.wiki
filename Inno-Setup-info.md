# Artikel over het maken van een simpele installer
https://medium.com/@aleksej.gudkov/inno-setup-example-creating-a-simple-installer-73aa59941feb

#Inno Setup manual
https://jrsoftware.org/ishelp

# Logging
Inno Setup kan het verloop van de installatie loggen. Hiervoor moeten er twee dingen gedaan worden, bleek na Googlen en wat getest:
1. In het setupbestand van inno setup (een .iss bestand) moet je in de sectie [Setup] de volgende regel toevoegen: 'SetupLogging=yes'
2. In datzelfde bestand moet je (waarschijnlijk) een nieuwe sectie waarin je Delphi (Pascal) code kan opnemen. Dat doe je door de tekst '[Code]'toe te voegen. Binnen deze sectie zet je onderstaande Delph code:

```delphi
procedure CurStepChanged(CurStep: TSetupStep);
var
  logfilepathname, logfilename, newfilepathname: string;
begin
  logfilepathname := ExpandConstant('{log}');
  logfilename := ExtractFileName(logfilepathname);
  newfilepathname := ExpandConstant('{app}\') + logfilename;

  if CurStep = ssDone then
  begin
    FileCopy(logfilepathname, newfilepathname, false);
  end;
end; 
```
Zonder de Delphi code wordt er niets gelogd, dat heb ik getest!
De bron van bovenstaande informatie, vind je [hier](https://stackoverflow.com/questions/5116217/how-can-i-log-inno-setup-installations)

# Noodzaak van Inno Setup logging.
Dat is handig, want zolang de C# console applicatie binnen de installer nog niet is opgestart, wordt er ook nog niets gelogd. En dat is jammer gezien een test van een voorlopige installer op de werkcomputers van Jan Kampen en Toon Helmer. Beide konden (uiteindelijk) de installer niet uitvoeren, omdat de C# applicatie een passende .NET omgeving op de doelmachine nodig heeft. Daar konden de heren achterkomen omdat ze computerexperts zijn. De gemiddelde Elektrotechniek is dat echt niet. En die laatste groep is dus juist de doelgroep en dus is logging belangrijk om al doende te leren hoe verschillende windows versies reageren op de installer.

Hieronder staat een screenshot van de melding van een schone windows installatie (via docker) op de pc van Toon, en daarna de output van de pc van Jan. Eerst die van Toon:
<img width="1669" height="945" alt="afbeelding" src="https://github.com/user-attachments/assets/0555796a-69c7-4ad6-b830-9a0aa4ff78ce" />
en die van Jan:
<img width="945" height="532" alt="afbeelding" src="https://github.com/user-attachments/assets/3b84bd83-94be-4445-a852-1344293dbd2b" />


# Digital signing
Inno setup kan de software automatisch voorzien van digitale handtekeningen. Hoe zit dat met die digitale handtekeningen en wat is het gevolg als een installer of een ander stukje vreemde software niet digitaal ondertekend is. Dat weet ik nog niet goed genoeg. Op twee punten durf ik op moment van schrijven (9 december 2025 om 9:13 uur) te zeggen:
1. Mijn verwachting is dat een moderne Windows machine na dubbelklikken gaat weigert om die externe software te installeren of uit te voeren. 
2. Ik verwacht dat het nu nog wel mogelijk is om via "shift en rechtermuisknop" optie van het bestand aan of uit te zetten, waardoor windows alsnog tot executie overgaat. Maar dit punt stel ik maar even met iets minder zekerheid dan punt 1. Ik weet niet. tijd zal leren.

Wil je geen gezeik, dan moet je jouw software digitaal ondertekenen. Het beste is als je daar een officieel certificaat voor koopt, die ergens tussen de 100 en 300 euro schijnt te kosten en beperkt houdbaar is. Dat ga ik dus niet doen. Uiteindelijk heb ik gevonden hoe je met Powershell icm met de signtool uit de Windows Kit, een selfcertificate of self-signing kan doen. of dat gaat helpen om totale weigering of verwijdering van de installer door Windows Defender, weet ik dus niet. Tijd zal het leren.

#Digitale handtekening zonder te lappen
De standaard tutorials voor inno setup reppen niet over 'digital signing'. De tutorials die dat dan wel doen, gaan er vaak vanuit dat iemand een officieel digitaal certificaat heeft aangeschaft. Dat ben ik voorzeker niet van plan. In deze [Youtube video](https://www.youtube.com/watch?v=YrSwU0lfn1Q) wordt uitgelegd hoe je zelf een certificaat kunt aanmaken.
Onderstaande afbeelding laat de stappen zien:

<img width="1920" height="743" alt="afbeelding" src="https://github.com/user-attachments/assets/12827c98-1474-483a-aa61-f9c28761fa0c" />


## links digital signing
https://stackoverflow.com/questions/48946680/how-to-avoid-the-windows-defender-smartscreen-prevented-an-unrecognized-app-fro/66582477#66582477

https://www.powershellgallery.com/packages/AzureCodeSigning/0.2.15/Content/SignTool%5CSignTool.psm1
Een inno setup tut, met name interessant vanwege de signing:  https://www.youtube.com/watch?v=4s4rP9GYH0o
En dit filmpje is ook interessant: https://www.youtube.com/watch?v=ME9IFR1OP98
een introduction over inno setup (blog) : https://medium.com/@aleksej.gudkov/inno-setup-example-creating-a-simple-installer-73aa59941feb
https://stackoverflow.com/questions/252226/signing-a-windows-exe-file

https://stackoverflow.com/questions/19160779/innosetup-code-signing-certificate


