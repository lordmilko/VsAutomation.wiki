### Contents
* [Overview](#overview)
* [InProcComponent](#inproccomponent)
* [OutOfProcComponent](#outofproccomponent)
* [Writing Methods](#writing-methods)
* [Modifying Existing Features](#modifying-existing-features)
* [Injecting New Features](#injecting-new-features)
    * [Hardcoded](#hardcoded)
    * [Custom Builder](#custom-builder)
* [Returning Data](#returning-data)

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

An `InProcComponent` is defined by creating a new type derived from `InProcComponent` decorated with the `[InProcComponent]` attribute that contains a static instance creation method.

```c#
[InProcComponent]
class SolutionInternal : InProcComponent
{
    public static SolutionInternal Create() => new SolutionInternal();
}
```

The `[InProcComponent]` attribute defines the name of the static method that will create an instance of the type. By default, this value is `Create`, however in cases where you are extending an existing `InProcComponent` that already defines a static initialization method, you can utilize this attribute to specify an alternate static method that you've defined in your deriving type.

### OutOfProcComponent

An `OutOfProcComponent` is defined by declaring a type that derives from `OutOfProcComponent<T>` where `T` is the type of the `InProcComponent` you created above, with a constructor that passes a `VsInstance` to the `OutOfProcComponent<T>` constructor.

```c#
class Solution : OutOfProcComponent<SolutionInternal>
{
    public Solution(VsInstance instance) : base (instance)
    {
    }
}
```

### Writing Methods

Once you have defined your `InProcComponent` and `OutOfProcComponent` types, you are free to begin adding methods that achieve the functionality you desire.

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
    public SolutionInternal Create() => new SolutionInternal();

    public bool IsOpen() => GetDTE().Solution.IsOpen;
}
```

### Modifying Existing Features

When modifying the functionality of an existing *Feature Component*, as there are no methods to expose it is sufficient to simply utilize the default `VsInstance` type, but instructing `VsInstance to create the *Feature Component* from your custom type, as opposed to the default types defined by VsAutomation.

Suppose you don't like the current behavior of the `Solution.IsOpen()` method, and you would prefer `IsOpen()` always returns `False`. You could achieve this as follows

```c#
class SolutionEx : Solution
{
    public override bool IsOpen() => false;
}
```

To instruct `VsInstanceProvider` to create a `VsInstance` utilizing your custom `SolutionEx` type, instead of the default `Solution` type, you can create a custom `VsTypeFactoryBuilder` that utilizes a custom `VsInstance` builder that defines a custom expression for creating a `Solution` object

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

### Injecting New Features

Suppose you wanted to implement functionality specific to managing C# projects, however you find that - as a general purpose library - VsAutomation does not actually implement such behavior. You can potentially implement a new `CSharp` / `CSharpInternal` feature deriving from `OutOfProcComponent` and `InProcComponent` respectively, but you have no way to make that feature property show up on the `VsInstance` type returned from `VsInstanceProvider.Create`.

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

The advantage of hardcoding the feature implementation is that you don't have to mess around with implementing a custom `VsInstanceBuilder* that incorporates the new functionality of your type. The downside of course is that, depending on your scenario, it could be useful to you to be able to replace your `CSharp` implementation by either you or the consumers of your product.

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

### Returning Data

When developing *Feature Components*, it is important to note that you cannot simply return types that are retrieved from Visual Studio across the process boundary. All types that are returned from `InProcComponent` members must be marked as `[Serializable]`, and must **not** hold references to objects that were retrieved inside the Visual Studio process. As such, when you want to return a complex object from Visual Studio containing multiple properties, your best bet is to simply define a simple POCO object that holds the primitive values from the original remote object.

```c#
//ERROR: EnvDTE.Expression is not [Serializable]
[Serializable]
class Expression
{
    public string Name { get; }

    public EnvDTE.Expression Expression { get; }

    public Expression(EnvDTE.Expression expression)
    {
        Name = expression.Name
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