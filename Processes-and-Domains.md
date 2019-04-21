#### Domains

AppDomainAlternative wraps [processes](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.process) with an abstract [Domain](https://github.com/CyAScott/AppDomainAlternative/blob/master/src/AppDomainAlternative/Domains.cs) class which facilitates remoting class instances between processes similar to AppDomains. The Domain class has the following properties:

* `Channels` - This property is a collection channels used for managing remoting instances between domains/processes. A channel is a duplexed communication stream used to communicate remoting information across the process barrier. This property may be null if the domain has no parent.
    * `AsObservable` - Is an [observable](https://docs.microsoft.com/en-us/dotnet/api/system.iobservable-1) stream of channels used for remoting. This observable stream can be used to process code when new channels are created as they are created.
    * `CreateInstance` - Opens a channel for remoting an instance with another domain. This method can be used to replicate the AppDomain features provided by the `CreateInstance`, `CreateInstanceAndUnwrap`, `CreateInstanceFrom`, and `CreateInstanceFromAndUnwrap` methods.
    * `GetInstanceOf<T>` - This async method gets either an existing or the next created remoting instance of a type `T`.
    * `NewChannel` - Is an event that is invoked when new channels are created for remoting an instance.
* `Process` - This property represents the process the domain instance wraps.

#### CurrentDomain

The [CurrentDomain](https://github.com/CyAScott/AppDomainAlternative/blob/master/src/AppDomainAlternative/CurrentDomain.cs) instance is a Domain wrapper for the current process. The current domain instance can be accessed via the static property `Domains.Current` which is equivalent to `AppDomain.CurrentDomain` for AppDomains. The CurrentDomain class has the following properties:

* `this[int id]` - Gets a child domain/process by process id.
* `AddChildDomain` - Creates a child domain/process.
* `Count` - The number of living child domains/processes.
* `TryToGetChild` - Tries to get a child domain/process by process id.

#### ChildDomain

The [ChildDomain](https://github.com/CyAScott/AppDomainAlternative/blob/master/src/AppDomainAlternative/ChildDomain.cs) is a Domain wrapper for a child process created by the current domain. You can create a child process by using the `AddChildDomain` method like: `var childDomain = Domains.Current.AddChildDomain(new ProcessStartInfo("dotnet", "path to .Net Core assembly"));`