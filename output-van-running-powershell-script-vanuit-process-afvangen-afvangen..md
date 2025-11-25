Met behulp van Process.start() kun je eenvoudig een powershell omgeving opstarten. Het voordeel boven powershell.create() is dat bij process.start() mij bekend is hoe je de powershell omgeving als "administrator" kan starten.

# Process.start()
Klasse Process is een onderdeel van de .Net bibliotheek System.Diagnostics. De online documentatie over deze klasse vind je [hier](https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.process?view=net-9.0)
Een 'myProcess' object maak je aan met de volgende code: `Process myProcess = new Process()`.
Hierdoor wordt er een standaard omgeving gecreëerd, waaronder een [StartInfo](https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.process.startinfo?view=net-9.0) property. Via de datamembers van dit [ProcessStartInfo](https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.processstartinfo?view=net-9.0) object kun je de noodzakelijk executie parameters instellen.
Op Internet vind ik twee manieren voor het aanmaken en starten van een process.

## starten via new Process
Een manier is te beginnen met de aanmaak van een Process object, deze in te stellen en dan te starten:
```cs
using (Process myProcess = new Process())
                {
                    myProcess.StartInfo.UseShellExecute = false;
                    // You can start any process, HelloWorld is a do-nothing example.
                    myProcess.StartInfo.FileName = "C:\\HelloWorld.exe";
                    myProcess.StartInfo.CreateNoWindow = true;
                    myProcess.Start();
                    // This code assumes the process you are starting will terminate itself.
                    // Given that it is started without a window so you cannot terminate it
                    // on the desktop, it must terminate itself or you can do it programmatically
                    // from this application using the Kill method.
                }
```

## starten via new ProcessStartInfo


# De output van process omleiden.
https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.process.standardoutput?view=net-9.0
