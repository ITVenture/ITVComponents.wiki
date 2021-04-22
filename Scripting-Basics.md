# CScript

## Introduction
The [ITVComponents.Scripting CScript NUget Package](https://www.nuget.org/packages?q=itvcomponents.scripting.cscript) Contains classes that can be used to:
- Execute an interpreted Script
- Execute parts or the entire script as compiled code
- Run and configure Linq Queries
- Execute single expressions in a Repl (Read-Evaluate-Print-Loop) context.

The Syntax that is used by the scripting is derived from JavaScript, but it has some useful extensions for the .Net Context.

The most special features of the Language are:
- Execution of single expressions like `'System.Console'.WriteLine("Hello World!")`
- Subscribe Events (or callbacks) of regular .Net objects with interpreted functions
- Implement Interfaces with interpreted code
- Load types dynamically from any accessible assembly
- Switch between native compiled and interpreted code and share objects.
- Use multiple native script configurations (with used assemblies/namespaces) to run your native code.

## Used classes
From code you will use the following classes:
- ITVComponents.Scripting.CScript.Core.ExpressionParser
- ITVComponents.Scripting.CScript.Core.ExternalMethods.ExternalMethodHelper (and ExternalMethodAttribute/DefaultParameterAttribute)
- ITVComponents.Scripting.CScript.ScriptFile<TOutput>

### ExpressionParser
The most simple way of using the ExpressionParser is, by simply calling
```csharp
ExpressionParser.Parse("20*2+2", new Dictionary<string,object>());
```
you can do the same, using the ParseBlock method like
```csharp
ExpressionParser.ParseBlock(@"a=20;
b=2;
c=2;
return a*b+c;", new Dictionary<string,object>());
```

With the Dictionary, you can pass in values, you want to use in the Script. All objects can be used the same way, you would use them in c# with one exception. If you pass a `System.Reflection.Type`, you can use it like you would use the class it describes in c#.
```csharp
ExpressionParser.Parse(@"Console.WriteLine(""Hello World!"")", new Dictionary<string,object>{
 {"Console", typeof(System.Console)}
});
```
