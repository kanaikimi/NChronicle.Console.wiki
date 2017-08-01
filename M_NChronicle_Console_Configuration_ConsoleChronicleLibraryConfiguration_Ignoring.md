# ConsoleChronicleLibraryConfiguration.Ignoring Method (ChronicleLevel[])
 

Ignore records of the specified *levels*.

**Namespace:**&nbsp;[NChronicle.Console.Configuration](N_NChronicle_Console_Configuration)<br />**Assembly:**&nbsp;NChronicle.Console (in NChronicle.Console.dll) Version: 1.0.3.0 (1.0.3.0)

## Syntax

**C#**<br />
``` C#
public void Ignoring(
	params ChronicleLevel[] levels
)
```

**VB**<br />
``` VB
Public Sub Ignoring ( 
	ParamArray levels As ChronicleLevel()
)
```

**F#**<br />
``` F#
member Ignoring : 
        levels : ChronicleLevel[] -> unit 

```


#### Parameters
&nbsp;<dl><dt>levels</dt><dd>Type: ChronicleLevel[]<br />ChronicleLevels to ignore records of.</dd></dl>

## Remarks
This can be invoked multiple times with further *levels* to ignore, therefore invoking Ignoring(ChronicleLevel[]) once with 3 ChronicleLevels and invoking Ignoring(ChronicleLevel[]) 3 times with each of the same ChronicleLevels is semantically synonymous. As an exception, as the default collection of record levels listened to are volatile, if the levels listened to are still their default, invoking Ignoring(ChronicleLevel[]) will clear these levels and ignore records only of those *levels* specified in that and future invocations. The default listened to levels are: CriticalWarningSuccessInfo

## See Also


#### Reference
[ConsoleChronicleLibraryConfiguration Class](T_NChronicle_Console_Configuration_ConsoleChronicleLibraryConfiguration)<br />[Ignoring Overload](Overload_NChronicle_Console_Configuration_ConsoleChronicleLibraryConfiguration_Ignoring)<br />[NChronicle.Console.Configuration Namespace](N_NChronicle_Console_Configuration)<br />[ConsoleChronicleLibraryConfiguration.ListeningTo(ChronicleLevel[])](M_NChronicle_Console_Configuration_ConsoleChronicleLibraryConfiguration_ListeningTo)<br />[ConsoleChronicleLibraryConfiguration.ListeningToAllLevels()](M_NChronicle_Console_Configuration_ConsoleChronicleLibraryConfiguration_ListeningToAllLevels)<br />[ConsoleChronicleLibraryConfiguration.NotListening()](M_NChronicle_Console_Configuration_ConsoleChronicleLibraryConfiguration_NotListening)<br />
