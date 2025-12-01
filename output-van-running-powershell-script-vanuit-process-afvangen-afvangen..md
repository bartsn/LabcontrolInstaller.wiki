Met behulp van Process.start() kun je eenvoudig een powershell omgeving opstarten. Het voordeel boven powershell.create() is dat bij process.start() mij bekend is hoe je de powershell omgeving als "administrator" kan starten.

# Process.start()
Klasse Process is een onderdeel van de .Net bibliotheek System.Diagnostics. De online documentatie over deze klasse vind je [hier](https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.process?view=net-9.0)
Een 'myProcess' object maak je aan met de volgende code: `Process myProcess = new Process()`.
Hierdoor wordt er een standaard omgeving gecreëerd, waaronder een [StartInfo](https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.process.startinfo?view=net-9.0) property. Via de datamembers van dit [ProcessStartInfo](https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.processstartinfo?view=net-9.0) object kun je de noodzakelijk executie parameters instellen.
Op Internet vind ik twee manieren voor het aanmaken en starten van een process. Het uiteindelijke resultaat is in beide gevallen hetzelfde: een omgeving waarin jouw applicatie runt, met een pointer die daarnaar toe wijst.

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
}
```

## starten via new ProcessStartInfo
Maar je kunt ook eerst alle parameters eerst instellen en dan meteen het process starten.

```cs
var startInfo = new ProcessStartInfo()
{
    FileName = "powershell.exe",
    Arguments = $"-ExecutionPolicy ByPass -File \"{ps1File}\"",
    UseShellExecute = false,
    Verb = "runas",  // <--- elevation
    RedirectStandardOutput = true
};
Process p = Process.Start(startInfo);
```

# De output van process omleiden.
Het [startinfo object/property heeft een aantal members waarmee je meldingen uit het process kunt omleiden. Dat zijn:
```cs            
process.StartInfo.RedirectStandardInput = true;
process.StartInfo.RedirectStandardOutput = true;
process.StartInfo.RedirectStandardError = true;
```
Daarnaast kun je nog aangeven of wel of niet een los command shell wilt zien:
```cs            
process.StartInfo.CreateNoWindow = true;
process.StartInfo.UseShellExecute = false;
```            
Zie ook [bron](https://gist.github.com/AlexMAS/276eed492bc989e13dcce7c78b9e179d) van bovenstaande.
Voor meer uitleg over de omleiding van de standardoutput zie deze [link](https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.process.standardoutput?view=net-9.0)

Op laatste genoemde link kun je ook vinden hoe uit de standard output stream moet lezen. Dat kan, naar keuze synchroon en asynchroon.
Dat laatste is bij de installer gewenst, maar ik heb het idee dat gegeven voorbeeld wat aan de simpele kant is. 
```cs    
using System;
using System.Diagnostics;

public class Example
{
    public static void Main()
    {
        var p = new Process();
        p.StartInfo.UseShellExecute = false;
        p.StartInfo.RedirectStandardOutput = true;
        string eOut = null;
        p.StartInfo.RedirectStandardError = true;
        p.ErrorDataReceived += new DataReceivedEventHandler((sender, e) =>
                                   { eOut += e.Data; });
        p.StartInfo.FileName = "Write500Lines.exe";
        p.Start();

        // To avoid deadlocks, use an asynchronous read operation on at least one of the streams.  
        p.BeginErrorReadLine();
        string output = p.StandardOutput.ReadToEnd();
        p.WaitForExit();

        Console.WriteLine($"The last 50 characters in the output stream are:\n'{output.Substring(output.Length - 50)}'");
        Console.WriteLine($"\nError stream: {eOut}");
    }
}
// The example displays the following output:
//      The last 50 characters in the output stream are:
//      'ritten: 99,80%
//      Line 500 of 500 written: 100,00%
//      '
//
//      Error stream: Successfully wrote 500 lines.
```

Voor informatie en een voorbeeld omtrent omleiden van de standaard input zie de [link](https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.processstartinfo.redirectstandardinput?view=net-10.0)



Op internet wordt asynchroon uitlezen op heel veel manieren uitgevoerd. Wat de beste wijze is, weet ik niet.
