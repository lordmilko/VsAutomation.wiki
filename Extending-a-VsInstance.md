### Contents
* [Overview](#overview)
* [InProcComponent](#inproccomponent)
* [OutOfProcComponent](#outofproccomponent)
* [Writing Methods](#writing-methods)
* [Modifying Existing Features](#modifying-existing-features)
* [Injecting New Features](#injecting-new-features)
    * [Hardcoded](#hardcoded)
    * [Custom Builder](#custom-builder)
* [IPC Data Transfer](#ipc-data-transfer)
* [Debugging](#debugging)

### Overview

VsAutomation provides programmatic access to various aspects of Visual Studio via the use of *Feature Components*, which VsAutomation provides to you as members of the `VsInstance` type

```c#
instance.Solution.CreateSolution("TestProject");
```

Each *Feature Component* is defined by declaring a pair of types: an `InProcComponent` and an `OutOfProcComponent`

An `InProcComponent` represents the code of your feature that executes *inside* the Visual Studio process. The `OutOfProcComponent` by contrast exists in your process - the process that is utilizing the VsAutomation library - and provides the glue required to
* create the `InProcComponent` via IPC in the first place,
* achieve a piece of functionality from multiple `InProcComponent` API calls,
* transform the data returned from an `InProcComponent` to a type desired by your public facing API,
* or otherwise pass the request on without performing any modification.

### InProcComponent

An `InProcComponent` is defined by creating a new type derived from `InProcComponent` decorated with the `[InProcComponent]` attribute, containing a static method that creates an instance of the component.

```c#
[InProcComponent]
class SolutionInternal : InProcComponent
{
    public static SolutionInternal Create(VisualStudioInternal instance) => new SolutionInternal(instance);

    protected SolutionInternal(VisualStudioInternal instance) : base(instance)
    {
        instance.Solution = this;
    }
}
```

The `[InProcComponent]` attribute defines the name of the static method that will create an instance of the type. By default, this value is `Create`, however in cases where you are extending an existing `InProcComponent` that already defines a static initialization method, you can utilize this attribute to specify an alternate static method that you've defined in your deriving type.

```c#
[InProcComponent("CreateEx")]
class SolutionInternalEx : SolutionInternal
{
    public static SolutionInternalEx CreateEx(VisualStudioInternal instance) => new SolutionInternalEx(instance);

    protected SolutionInternalEx(VisualStudioInternal instance) : base(instance)
    {
    }
}
```

In order access existing `InProcComponent` objects across feature categories, a reference to each object should be stored in the common `VisualStudioInternal` of the `VsInstance` from the constructor of each component. When overriding an existing component, the base type's existing constructor will already do this. When implementing a new component however, if you wish to provide access to your component across object instances, you can either create a new component on demand as required or create a custom implementation of `VisualStudioInternal` that contains your new member

```c#
//Create a new instance of your InProcComponent in each class you need to use it in manually
[InProcComponent]
public class FooInternal : InProcComponent
{
    private BarInternal Bar = new BarInternal();
}
```
```c#
//Implement a custom VisualStudioInternal implementation that provides access to your component

/*******************************************
 * Implementation                          *
 *******************************************/
public class VsInstanceEx : VsInstance
{
    ...

    //Instruct the VsInstance to create the VisualStudioInternal instance from a custom type
    protected override VisualStudioInternal CreateVisualStudioInternal() =>
        CreateVisualStudioInternal<VisualStudioInternalEx>();
}

[InProcComponent("CreateEx")]
public class VisualStudioInternalEx : VisualStudioInternal
{
    public static VisualStudioInternalEx CreateEx() => new VisualStudioInternalEx();

    //Add additional members to the VisualStudioInternal instance
    public FooInternal Foo { get; set; }
}

/*******************************************
 * Usage                                   *
 *******************************************/
[InProcComponent]
public class FooInternal : InProcComponent
{
    ...

    //Assign your component to your new VisualStudioInternalEx member
    public FooInternal(VisualStudioInternalEx instance) : base(instance)
    {
        instance.Foo = this;
    }
}

[InProcComponent]
public class BarInternal : InProcComponent
{
    ...

    //Cast the base VisualStudioInternal instance to your custom type
    protected new VisualStudioInternalEx Instance => base.Instance;

    public void DoStuff()
    {
        //And access the new members and components that you added to it from inside of another component
        Instance.Foo.Baz();

        ...
    }
}
```

### OutOfProcComponent

An `OutOfProcComponent` is defined by declaring a type that derives from `OutOfProcComponent<T>` where `T` is the type of the `InProcComponent` you created above, with a constructor that passes a `VsInstance` to the base `OutOfProcComponent<T>` constructor.

```c#
class Solution : OutOfProcComponent<SolutionInternal>
{
    public Solution(VsInstance instance) : base (instance)
    {
    }
}
```

### Writing Methods

Once you have defined your `InProcComponent` and `OutOfProcComponent` types, you are free to begin adding methods that achieve the functionality you desire. VsAutomation provides a number of utility methods for performing actions on the UI thread, JTF, DTE or with services returned from the `GlobalProvider` that you'd normally interface with when writing a Visual Studio extension.

```c#
class Solution : OutOfProcComponent<SolutionInternal>
{
    public Solution(VsInstance instance) : base (instance)
    {
    }

    public bool IsOpen() => InProc.IsOpen();
}

[InProcComponent]
class SolutionInternal : InProcComponent
{
    public static SolutionInternal Create() => new SolutionInternal();

    public bool IsOpen() => GetDTE().Solution.IsOpen;
}
```

### Modifying Existing Features

All API methods that are exposed from VsAutomation components are marked as `virtual`, allowing you to override them in a derived class. This allows you to modify the behavior of existing functionality VsAutomation implements, if you find it does not suit your liking.

For example, suppose you don't like the current behavior of the `Solution.IsOpen()` method, and you would prefer `IsOpen()` always returns `False`. You could achieve this as follows

```c#
class SolutionEx : Solution
{
    public override bool IsOpen() => false;
}
```

To instruct `VsInstanceProvider` to create a `VsInstance` utilizing your custom `SolutionEx` type, instead of the default `Solution` type, you can create a custom `VsTypeFactoryBuilder` that utilizes a custom `VsInstanceBuilder` that defines a custom expression for creating a `Solution` object

```C#
//Create a VsInstance whose Solution property is actually a SolutionEx object (shorthand)
var instance = VsInstanceProvider.Create(d => d.WithInstanceBuilder(b => b.WithSolution(i => new SolutionEx(i))));
```

Because most of the time you will likely be modifying the behavior of the `VsTypeFactoryBuilder.Default` and `VsInstanceBuilder.Default` respectively, VsAutomation provides convenience methods that automatically pass these values to a *lambda* you specify instead, allowing you to use a simple shorthand for customizing behavior. If you wanted to build your `VsTypeFactoryBuilder` and `VsInstanceBuilder` objects separately, you could do so and then pass them to `VsInstanceProvider.Create`.

```c#
//Create a VsInstance whose Solution property is actually a SolutionEx object (verbose)
var instanceBuilder = VsInstanceBuilder.Default.WithSolution(i => new SolutionEx(i));

var factoryBuilder = VsTypeFactoryBuilder.Default.WithInstanceBuilder(instanceBuilder);

var instance = VsInstanceProvider.Create(factoryBuilder);
```

Note that since by default `VsInstanceProvider.Create` returns a value of type `VsInstance`, properties like `Solution` on `VsInstance` objects will always typed as the base type `Solution`, not `SolutionEx`, `Solution2`, or whatever custom solution implementation you may provide. As such, if you are attempting to add *additional* methods to an existing feature component, to avoid having to cast to the correct object type everywhere you will likely be better off defining a custom `VsInstance` that does the cast for you. For more information on creating derived `VsInstance` types, please see the following section below.

### Injecting New Features

Suppose you want to achieve some functionality pertaining to *solutions*, but you find that the default `Solution` type does not implement this functionality. You can implement this functionality yourself by creating a type that both derives from `Solution` that implements the functionality, as well as a type that derives from `VsInstance` that overrides the default *Solution* property to cast it to the type of your custom implementation.

```c#
class SolutionEx : Solution
{
    public void Foo()
    {
        ...
    }
}

class VsInstanceEx : VsInstance
{
    public new SolutionEx Solution => (SolutionEx) base.Solution;

    protected internal VsInstanceEx(VsHost host, IVsInstanceBuilder builder) : base(host, builder)
    {
    }
}
```

You can then create a `VsInstanceEx` object as follows

```c#
var instance = VsInstanceProvider.Create<VsInstanceEx>(d => d.WithInstanceBuilder(ib => ib.WithInitializer((h, b) => new VsInstanceEx(h, b)).WithSolution(i => new SolutionEx(i))));

instance.Solution.Foo();
```

Say however that, rather than modifying an existing feature component, you want to implement a brand new feature containing functionality specific to managing C# projects. As VsAutomation is a general purpose library that does not include functionality specific to any particular programming language, if you want to do things like programmatically add NuGet packages to projects you will have to implement this yourself. You can potentially implement a new `CSharp` / `CSharpInternal` feature deriving from `OutOfProcComponent` and `InProcComponent` respectively, but you have no way to make that feature property show up on the `VsInstance` type returned from `VsInstanceProvider.Create`.

In order to get this new `CSharp` feature to appear, you will need to create a *new* `VsInstance* type that includes your `CSharp` feature. Depending on how fancy you want to get, there are a couple of ways to do this.

#### Hardcoded

The easiest way to add a new feature component is to simply hardcode the exact implementation of the feature into your derived `VsInstance` type.

```c#
class CSharpVsInstance : VsInstance
{
    public CSharp CSharp { get; }

    public CSharpVsInstance(VsHost host, VsInstanceBuilder builder) : base(host, builder)
    {
        CSharp = new CSharp(this);
    }
}
```

The advantage of hardcoding the feature implementation is that you don't have to mess around with implementing a custom `VsInstanceBuilder*` that incorporates the new functionality of your type. The downside of course is that, depending on your scenario, it could be useful to you to be able to replace your `CSharp` implementation by either you or the consumers of your product.

Once you have your `CSharpVsInstance` type, you can instruct the default `VsInstanceBuilder` to create an instance of a `CSharpVsInstance` instead of a `VsInstance` when new instances of Visual Studio are launched.

```c#
var instance = VsInstanceProvider.Create<CSharpVsInstance>(d => d.WithInstanceBuilder(i => i.WithInitializer((h, b) => new CSharpVsInstance(h, b))));
```

#### Custom Builder

If you would like the feature components of your custom `VsInstance` to be extendable in the same way VsAutomation's default `VsInstance` features are, you can achieve this by implementing a custom `VsInstanceBuilder` that your custom `VsInstance` will use to create instances of its feature components.

The following demonstrates the principles of achieving this

```c#
/// <summary>
/// Represents a custom <see cref="VsInstance"/> that adds a <see cref="CSharp"/> property.
/// </summary>
class CSharpVsInstance : VsInstance
{
    public CSharp CSharp { get; }

    public CSharpVsInstance(VsHost host, CSharpVsInstanceBuilder builder) : base(host, builder)
    {
        CSharp = builder.CSharp(this);
    }
}

/// <summary>
/// Represents a custom <see cref="VsInstanceBuilder{TBuilder}"/> for building a <see cref="CSharpVsInstance"/>.
/// </summary>
class CSharpVsInstanceBuilder : VsInstanceBuilder<CSharpVsInstanceBuilder>
{
    public static readonly CSharpVsInstanceBuilder Default = new CSharpVsInstanceBuilder(null);

    internal Func<CSharpVsInstance, CSharp> CSharp;

    protected CSharpVsInstanceBuilder(CSharpVsInstanceBuilder previous) : base(previous)
    {
        CSharp = previous?.CSharp ?? (v => new CSharp(v));
    }

    public CSharpVsInstanceBuilder WithCSharp(Func<CSharpVsInstance, CSharp> value) =>
        With(value, (b, v) => b.CSharp = v);

    protected override CSharpVsInstanceBuilder NewInstance() => new CSharpVsInstanceBuilder(this);

    protected override VsInstance DefaultInitializer(VsHost host, CSharpVsInstanceBuilder builder) =>
        new CSharpVsInstance(host, builder);
}
```

By default the builder will create an instance of type `CSharp`. This can be overridden by specifying a value to the `WithCSharp` method. As builder objects are immutable, each time a method like `WithCSharp` is used, the `With` method on the base class:
* validates that the value specified is not null,
* creates a new builder via the `NewInstance` method,
* and then passes the new builder along with the specified value to a lambda that specifies how to apply the value to the new object.

If a custom initializer for the `VsInstance` is not specified via the `WithInitializer` method (inherited from `VsInstanceBuilder<T>`), the `DefaultInitializer` method will be used to create the `VsInstance` method that is ultimately returned from `VsInstanceProvider.Create`.

You can then create `CSharpVsInstance` objects as follows

```c#
var instance = VsInstanceProvider.Create<CSharpVsInstance>(d => d.WithInstanceBuilder(CSharpVsInstanceBuilder.Default));
```

or chain customizations as you would with the default `VsInstanceBuilder` type

```c#
CSharpVsInstanceBuilder.Default.WithEditor(i => new EditorEx(i)).WithCSharp(i => new CSharpEx(i));
```

### IPC Data Transfer

When developing *Feature Components*, it is important to note that you cannot simply return types that are retrieved from Visual Studio across the process boundary. All types that are returned from `InProcComponent` members must be marked as `[Serializable]`, and must **not** hold references to objects that were retrieved inside the Visual Studio process. As such, when you want to return a complex object from Visual Studio containing multiple properties, your best bet is to simply define a simple POCO object that holds the primitive values from the original remote object.

```c#
//ERROR: EnvDTE.Expression is not [Serializable]
[Serializable]
class Expression
{
    public string Name { get; }

    //ERROR: EnvDTE.Expression is not [Serializable]
    public EnvDTE.Expression Expression { get; }

    public Expression(EnvDTE.Expression expression)
    {
        Name = expression.Name

        //ERROR: EnvDTE.Expression is not [Serializable]
        Expression = expression;
    }
}
```
```c#
//OK: no reference to EnvDTE.Expression is maintained
[Serializable]
class Expression
{
    public string Name { get; }

    public Expression(EnvDTE.Expression expression)
    {
        Name = expression.Name
    }
}
```

Similarly, any values you wish to pass *to* Visual Studio should also be marked as `[Serializable]`, or can alternatively be extracted from a non-serializable object via the external interface method your `OutOfProcComponent` provides over the `InProcComponent`

```c#
class CSharp : OutOfProcComponent<CSharpInternal>
{
    public void AddPackage(Package package)
    {
        InProc.AddPackage(package.Name, package.Path);
    }
}

class CSharpInternal : InProcComponent
{
    public void AddPackage(string name, string path)
    {
        ...
    }
}
```

The .NET runtime will not always give you a clear error when you accidentally pass a non-serializable type across the process boundary, so please keep this in mind when performing inter-process communication.

### Debugging

When developing VsAutomation extensions in Visual Studio, sometimes you may need to debug your `InProcComponent` inside the remote Visual Studio process your application spawned. VsAutomation can automatically attach *your* instance of Visual Studio to the *remote* instance by specifying the `VsInstanceOptions.Debugger` property to `true`, thereby allowing you to set breakpoints and step through your `InProcComponent` code.

```c#
var instance = VsInstanceProvider.Create(d => d.WithDebugger());
```

Alternatively, you can also call the `AttachDebugger()` method of the `VsInstance` if you wish to attach the debugger manually after the instance has been created. The debugger can then similarly be detached via the `DetachDebugger()` method. Utilizing either of these two methods will automatically generate [compiler warnings](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/compiler-messages/cs0618) in your code so you remember to remove them once everything is working.

VsAutomation will only attach a debugger to the remote Visual Studio instance when it detects that the process that it is running under is *also* being debugged as well (i.e. if you simply *run* a unit test that utilized VsAutomation instead of debugging it, the debugger will not actually be attached). VsAutomation will automatically disconnect your Visual Studio instance from the remote Visual Studio instance when the `Close()` or `Dispose()` methods of the `VsInstance` object are called.