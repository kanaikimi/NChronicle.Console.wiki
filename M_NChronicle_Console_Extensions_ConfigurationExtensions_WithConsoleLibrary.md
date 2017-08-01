# ConfigurationExtensions.WithConsoleLibrary Method 
 

Create and add a [ConsoleChronicleLibrary](T_NChronicle_Console_ConsoleChronicleLibrary) to the specified ChronicleConfiguration.

**Namespace:**&nbsp;[NChronicle.Console.Extensions](N_NChronicle_Console_Extensions)<br />**Assembly:**&nbsp;NChronicle.Console (in NChronicle.Console.dll) Version: 1.0.3.0 (1.0.3.0)

## Syntax

**C#**<br />
``` C#
public static ConsoleChronicleLibrary WithConsoleLibrary(
	this ChronicleConfiguration config
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function WithConsoleLibrary ( 
	config As ChronicleConfiguration
) As ConsoleChronicleLibrary
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member WithConsoleLibrary : 
        config : ChronicleConfiguration -> ConsoleChronicleLibrary 

```


#### Parameters
&nbsp;<dl><dt>config</dt><dd>Type: ChronicleConfiguration<br />The ChronicleConfiguration for which to add the [ConsoleChronicleLibrary](T_NChronicle_Console_ConsoleChronicleLibrary).</dd></dl>

#### Return Value
Type: [ConsoleChronicleLibrary](T_NChronicle_Console_ConsoleChronicleLibrary)<br />The created [ConsoleChronicleLibrary](T_NChronicle_Console_ConsoleChronicleLibrary).

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type ChronicleConfiguration. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
[ConfigurationExtensions Class](T_NChronicle_Console_Extensions_ConfigurationExtensions)<br />[NChronicle.Console.Extensions Namespace](N_NChronicle_Console_Extensions)<br />
