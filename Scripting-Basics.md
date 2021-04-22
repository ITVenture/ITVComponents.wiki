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
or
```csharp
var myList = (List<string>)ExpressionParser.ParseBlock(@"retVal = new List<#string>();
retVal.Add(""Hello World!"");
return retVal;", new Dictionary<string,object>{
 {"List", typeof(System.Collections.Generic.List<>)},
 {"string", typeof(string)}
});
Console.WriteLine(myList.FirstOrDefault());
```

Both methods (Parse and ParseBlock) have 2 more overloads:
- one that takes an IDisposable replSession
- one that takes an object implicitContext

Let's take a look at the overload with the object implicitContext. Assume that you have an object that implements the following interface:
```csharp
public interface Fubar
{
  string Pattern {get;set;}
  int Position{get;set;}
  decimal Price{get;set;}
  string FormatValues();
}
```
in the above examples, you would do something like
```csharp
var result = ExpressionParser.ParseBlock(@"Obj.Pattern = ""Position {0:000} -> {1:0.00}"";
Obj.Position = 1;
Obj.Price = 1.99M;
return Obj.FormatValues();", new Dictionary<string,object>{
 {"Obj", new MyFubarImpl()}
});
```
With the implicitContext overload you can do:
```csharp
var result = ExpressionParser.ParseBlock(@"Pattern = ""Position {0:000} -> {1:0.00}"";
Position = 1;
Price = 1.99M;
return FormatValues();", new MyFubarImpl());
```

To understand the overload with the IDisposable replContext, we need to take a look at the method BeginRepl:
```csharp
public static IDisposable BeginRepl(IDictionary<string, object> baseValues, InitializeScopeVariables scopePreparer)
```
This will create a repl context, you can use over multiple Parse / ParseBlock calls which means, you could put it into a console application and actually write an interpreter
You also may have seen, that overloads of ParseBlock, that do not use an IDisposable, have an optional parameter called scopeInitializer.
the same type is expected for BeginRepl, but it's not optional. If you do not pass a value on the Parse / ParseBlock calls, it will simply call:
```csharp
a =>DefaultCallbacks.PrepareDefaultCallbacks(a.Scope, a.ReplSession)
```
so, let's do the same for our interpreter:
```csharp
using (var context = ExpressionParser.BeginRepl(new Dictionary<string,object>(), a =>DefaultCallbacks.PrepareDefaultCallbacks(a.Scope, a.ReplSession)))
{
  while(true)
  {
    Console.WriteLine(ExpressionParser.Parse(Console.ReadLine(),context));
  }
}
```
This, of course is not really a viable interpreter, as it will crash as soon, as you will enter an invalid expression, but you get the idea..
