Op deze wikipagina vind je allerlei informatie over werken met Powershell en powershell scripts.

# Powershell en ontwikkelaars.

Via Paul Klop een link gekregen naar deze site: https://learn.microsoft.com/en-us/dotnet/core/install/windows#users-and-developers
Hier vind je info over het downloaden van de (juist) .NET core framework bedoeld om software te maken en te kunnen testen. Zie ook sectie over logging op de wiki pagina van inno setup in deze repo.
Hier is de link om .NET te downloaden:
https://dotnet.microsoft.com/en-us/download


# Ontwikkeling van een installatie script

Ruim twee jaar ontwikkelen van Labcontrol heeft een interessant inzicht opgeleverd: het lastigste deel van de ontwikkeling is de vraag: hoe komt labcontrol op een student laptop. Nooit gedacht dat dit zo lastig is, maar dat is het wel. De eerste poging was een geschreven stap voor stap installatiehandleiding. Maar dat werkt niet. Er zijn te veel stappen nodig en het is moeilijk om de handleiding zo te schrijven dat studenten exact, letterlijk en zonder eigen interpretaties, de handleiding precies uitvoeren. Daarom begonnen met het maken van een installer. Inno Setup kan veel, maar is lastig. Batch van dos is toch wel te oud aan het worden en integreert niet meer lekker met Windows 10 of 11. Daarom gekozen voor de optie Powershell.
## interessante linkjes
Zie https://lazyadmin.nl/powershell/download-file-powershell/ Downloaden met powershell
uitvoeren file met powershell: https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/start-process?view=powershell-7.5
https://medium.com/@tomas.madajevas/retrieving-executables-output-in-powershell-68e91bdee721

https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.process.standardoutput?view=net-9.0

https://learn.microsoft.com/en-us/answers/questions/1334905/c-process-how-to-execute-powershell-command-with-a

### Output via een temp-file



https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_powershell_exe?view=powershell-5.1

https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/invoke-expression?view=powershell-7.5

https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_environment_variables?view=powershell-7.5

In onderstaande link staat iets te lezen over een socket verbinding vanuit Powershell
https://jen-hsuan-hsieh.gitbook.io/powershell-programming-and-relative-experience/chapter6-socket-programming
Nog eentje hierover, die meldt dat redirecting vanuit powershell naar iets anders dan een file, een pain in the ass is.
https://sushihangover.blogspot.com/2012/01/powershell-piping-standard-output-to.html
En ene meneer Gruber heeft er ook iets over geschreven: https://jackgruber.github.io/2018-05-11-ps-get-process-output/
En nog een kort artikel over sockets en powershell: https://rmauro.dev/socket-client-over-powershell/

Over downloaden van bestanden van een sharepoint: https://learn.microsoft.com/en-us/answers/questions/788342/powershell-script-to-download-specific-folders-fro
En hier nog een sharepoint downloader: https://github.com/tuxramos/PowerShell/blob/main/downloadSharepointFolder.ps1



Nog wat CS spul:
https://learn.microsoft.com/en-us/dotnet/standard/io/how-to-write-text-to-a-file

## redirecting in Powershell
Redirecting in powershell is niet moeilijk, maar het is wel een beetje gezeik om zowel output naar de stdout te hebben én tegelijkertijd die output te dumpen in een file. Waarschijnlijk moet je een functie maken die iets dumpt in een file.

## more advanced powershell shit
https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_automatic_variables?view=powershell-7.5




## Opstarten van een powershell script door knop te drukken in C# app

zie https://learn.microsoft.com/en-us/answers/questions/294005/how-to-call-a-powershell-script-from-resources-on

## Downloaden van bestanden van een Sharenet Pagina
https://github.com/tuxramos/PowerShell/blob/main/downloadSharepointFolder.ps1