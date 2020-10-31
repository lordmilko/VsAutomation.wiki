VsAutomation provides a highly extensible interface for spawning and customizing Visual Studio instances. The following table details some of the core types that are used within the VsAutomation framework.

### Core Types

| Name | Description |
| ---- | ----------- |
| `VsInstanceProvider` | Represents the entry point of the VsAutomation library. Provides the core interface for creating or attaching to Visual Studio instances that may or may not be based on custom configuration parameters
| `VsInstance` | Represents the core interface that is used to manipulate Visual Studio. Encapsulates a `VsHost` and provides various members for controlling various feature areas of Visual Studio.

### Builder Types

| Name                   | Description                                                                                                              |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `IVsTypeFactory`       | Responsible for actually creating the instances of many of the object types described on this page for use by the `VsInstanceProvider` to create a running `VsInstance`. |
| `VsTypeFactory`        | Represents the default implementation of an `IVsTypeFactory` for spawning the `VsInstallation`, `VsHost`, `VsInstance`, `IPCServerManager` and `VsInstanceOptions` objects required by VsAutomation to manipulate an instance of Visual Studio |
| `IVsInstanceBuilder`   | Represents a type that facilitates building a custom `VsInstance` with enhanced capabilities
| `VsInstanceBuilder`    | Represents a type that provides a fluent interface for building a custom `VsInstance` that modifies and extends the default feature sets included with the standard `VsInstance` type
| `VsInstanceBuilder<T>` | Represents a type that provides a fluent interface for building a custom `VsInstance` that modifies, extends and potentially expands upon the feature sets included with the standard `VsInstance` type via a derived type that may implement additional feature set members
| `VsTypeFactoryBuilder` | Represents an `IVsTypeFactory` that provides a fluent interface for modifying the behavior of an existing `IVsTypeFactory` type.

### Additional Types

| Name | Description |
| ---- | ----------- |
| `VsHost` | Encapsulates a Visual Studio process. Responsible for performing any external initialization tasks that may be required as well as finally spawning the Visual Studio process.
| `VsInstallation` | Represents a Visual Studio instance (from VS2015+) that exists on your system
| `IPCServerManager` | Provides the facilities for spawning and controlling an IPC Server in the remote Visual Studio process via an unspecified management technique
| `VsInstanceOptions` | Represents a set of customization options for modifying the spawned `VsInstance`
| `VsVersion` | Represents a version of Visual Studio you require, or would prefer to run
