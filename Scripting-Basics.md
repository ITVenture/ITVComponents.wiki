# CScript

## Introduction
The [ITVComponents.Scripting CScript NUget Package](https://www.nuget.org/packages?q=itvcomponents.scripting.cscript) Contains classes that can be used to:
- Execute an interpreted Script
- Execute parts or the entire script as compiled code
- Run and configure Linq Queries
- Execute single expressions in a Repl (Read-Evaluate-Print-Loop) context.

The Syntax that is used by the scripting is derived from JavaScript, but it has some useful extensions for the .Net Context.

The most special features of the Language are:
- Subscribe Events (or callbacks) of regular .Net objects with interpreted functions
- Implement Interfaces with interpreted code
- Load types dynamically from any accessible assembly
- Switch between native compiled and interpreted code and share objects.
- Use multiple native script configurations (with used assemblies/namespaces) to run your native code.
Langauge Features and Syntax is discussed in a separate article (see "Scripting Syntax")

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
public interface IFubar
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


### ExternalMethodHelper (and used attributes)

Assume, your system has an object, on which the user must have the possibility, to perform a specific operation. But the object is security relevant to your application and you don't want the user to be able to tamper it in any way.
One possibility would be, to write a decorator for your object, that enables the user to exactly, what it's supposed  to do. 
Another possibility is, to use an external method.
Let's say, you have a class
```csharp
public class SomeControllerObjectNotForTheUser
{
  //... lots of code, that must not be exposed to the user
  public void TheOneMethodTheUserMayPerform(string someArgument)
  {
    Console.WriteLine("User has called the one method!");
  }
}
```
To Decorate this method, you create a static class, let's call it UserMethods
```csharp
  public static class UserMethods
  {
    public static void TheOneMethodTheUserMayPerform(SomeControllerObjectNotForTheUser target, string someArgument)
    {
      target.TheOneMethodTheUserMayPerform(someArgument);
    }
  }
```
That's the basic decorator, that will allow you to call only that one method, but you still need the instance of the object, to perform this operation. Let's decorate our method with some attributes..
```csharp
  public static class UserMethods
  {
    [ExternalMethod]
    public static void TheOneMethodTheUserMayPerform([DefaultParameter(FixtureName="mySystemObject")]SomeControllerObjectNotForTheUser target, string someArgument)
    {
      target.TheOneMethodTheUserMayPerform(someArgument);
    }
  }
```
- The ExternalMethodAttribute marks a static method as callable directly from the scripting, if all defaultparameters are available
  - It also contains a public Property MappedMethodName that can be assigned, if you want to expose the method with a different name
- The DefaultParameterAttribute instructs the ExternalMethodHelper, to enrich the passed arguments from the scripts with some hidden fixture objects you can pass separately.

OK, but how will that thing come to my script?
Firstly, you need to register your external method in the ScriptHelper by calling
```csharp
ExternalMethodHelper.RegisterClass(typeof(UserMethods));
```
this method should be calld only once per class, but there's not exception if it's called multiple times, it will simply ignore them and log an error, if you have logging enabled.
To use this method, you do the following, and it doesn't matter, if you use Parse, ParseBlock or BeginRepl. 
Remember the callback, we used above for the BeginRepl call?
```csharp
a =>DefaultCallbacks.PrepareDefaultCallbacks(a.Scope, a.ReplSession)
```
change it to
```
a =>{
DefaultCallbacks.PrepareDefaultCallbacks(a.Scope, a.ReplSession);
ExternalMethodHelper.PrepareExpressionVariables(a.Scope, new Dictionary<string,object>{{"mySystemObject", myNonUserObject}});
}
```
Inside your Script/Expression, you just write `TheOneMethodTheUserMayPerform("SomeArgumentText")` and the method call will automatically enriched with your private object.
If you have a method, that has all parameters decorated with DefaultParameterAttribute, you can treat it like a variable.
Let's say you have the method
```csharp
[ExternalMethod(MappedMethodName="SomeSharedId")]
    public static void GetSomeIdYouWantToShare([DefaultParameter(FixtureName="mySystemObject")]SomeControllerObjectNotForTheUser target)
    {
      target.TheSharedIdOfHiddenObj;
    }
```
you could access it in your script, by simply saying
`fooVariable = SomeSharedId`

### ScriptFile<TOutput>
Let's say, you want your script to be located somewhere in your fileSystem. Of course, you could load it by yourself and execute it by calling ParseBlock.
But there's a much more elegant way, that also provides an exciting feature. But one step after another.
To Load a script from a file or a stream, you simply call
`var tmp = ScriptFile<string>.FromFile("myScriptFile.its");` or `var tmp = ScriptFile<string>.FromStream(myStreamPointingToAScript);` respectively.
After being initialized, use it in the same manner, as the ParseExpression/ParseBlock calls of ExpressionParser. There is no overload for implicitContext, but you can run the script by saying
```csharp
var response = tmp.Execute(new Dictionary<string,object>(), a =>DefaultCallbacks.PrepareDefaultCallbacks(a.Scope, a.ReplSession));
```

Maybe, you want the user to stick to some conventions, even when implementing only a dynamic module for your application. So, you define an interface. 
Let's recycle the Interface from above
```csharp
public interface IFubar
{
  string Pattern {get;set;}
  int Position{get;set;}
  decimal Price{get;set;}
  string FormatValues();
}
```
now, try the following:
```csharp
var tmp = ScriptFile<IFubar>.FromFile("myFubarScript.its");
var implementation= tmp.Execute(new Dictionary<string,object>(), a =>DefaultCallbacks.PrepareDefaultCallbacks(a.Scope, a.ReplSession));
implementation.Pattern= "{0}->{1}. That is a test-string";
implementation.Position = 13;
implementation.Price = 3.99M;
Console.WriteLine(implementation.FormatValues());
```

now put this in your 'MyFubarScript.its':
```javascript
return {
  string: 'System.String',
  Pattern: "",
  Position: 0,
  Price: 0M,
  FormatValues: function(){
    return string.Format(Pattern,Position,Price);
  }
};
```

## Conclusion
So that's about the basic usage of the Scriping engine. Find more information under "Scripting Tips & Tricks" or see "Scripting Syntax" for a Syntax reference of the CScript Language.