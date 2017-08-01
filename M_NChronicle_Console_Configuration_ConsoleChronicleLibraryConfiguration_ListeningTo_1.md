# ConsoleChronicleLibraryConfiguration.ListeningTo Method (String[])
 

Listen to records with at least one of the specified *tags*.

**Namespace:**&nbsp;[NChronicle.Console.Configuration](N_NChronicle_Console_Configuration)<br />**Assembly:**&nbsp;NChronicle.Console (in NChronicle.Console.dll) Version: 1.0.3.0 (1.0.3.0)

## Syntax

**C#**<br />
``` C#
public void ListeningTo(
	params string[] tags
)
```

**VB**<br />
``` VB
Public Sub ListeningTo ( 
	ParamArray tags As String()
)
```

**F#**<br />
``` F#
member ListeningTo : 
        tags : string[] -> unit 

```


#### Parameters
&nbsp;<dl><dt>tags</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a>[]<br />Tags to listen to records with.</dd></dl>

## Remarks
This can be invoked multiple times with further *tags* to listen to, therefore invoking ListeningTo(String[]) once with 3 tags and invoking ListeningTo(String[]) 3 times with each of the same tags is semantically synonymous.

## See Also


#### Reference
[ConsoleChronicleLibraryConfiguration Class](T_NChronicle_Console_Configuration_ConsoleChronicleLibraryConfiguration)<br />[ListeningTo Overload](Overload_NChronicle_Console_Configuration_ConsoleChronicleLibraryConfiguration_ListeningTo)<br />[NChronicle.Console.Configuration Namespace](N_NChronicle_Console_Configuration)<br />[ConsoleChronicleLibraryConfiguration.Ignoring(String[])](M_NChronicle_Console_Configuration_ConsoleChronicleLibraryConfiguration_Ignoring_1)<br />[ConsoleChronicleLibraryConfiguration.ListeningToAllTags()](M_NChronicle_Console_Configuration_ConsoleChronicleLibraryConfiguration_ListeningToAllTags)<br />
