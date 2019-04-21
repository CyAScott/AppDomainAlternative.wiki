AppDomainAlternative has a [default serializer](https://github.com/CyAScott/AppDomainAlternative/blob/master/src/AppDomainAlternative/Serializer/DefaultSerializer.cs) that uses the [BitConverter](https://docs.microsoft.com/en-us/dotnet/api/system.bitconverter) class for primitive types, the [Unicode](https://docs.microsoft.com/en-us/dotnet/api/system.text.encoding.unicode) class for strings, and the [BinaryFormatter](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.serialization.formatters.binary.binaryformatter) class for classes that are marked as [serializable](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/serialization/#making-an-object-serializable). It can also pass references to remoting instances shared between domains/processes similar to AppDomains passing references between domains for classes the inherit from `MarshalByRefObject`. **This serializer is not intended for use with untrusted domains/processes because of the many different security flaws with the BinaryFormatter class.**

## Custom Serializers

A custom serializer must implement the [IAmASerializer](https://github.com/CyAScott/AppDomainAlternative/blob/master/src/AppDomainAlternative/Serializer/IAmASerializer.cs) interface to replace the default one. Below is an example serializer that uses the [Newtonsoft JSON.Net](https://www.newtonsoft.com/json) serializer:

```
public class MyJsonSerializer : IAmASerializer
{
	public MyJsonSerializer(Func<IResolveProxyIds, JsonSerializerSettings> settingsFactory) =>
		SettingsFactory = settingsFactory ?? throw new ArgumentNullException(nameof(settingsFactory));

	public Func<IResolveProxyIds, JsonSerializerSettings> SettingsFactory { get; }

	public Task Serialize(BinaryWriter writer, Type valueType, object value, IResolveProxyIds resolver)
	{
		writer.Write(JsonConvert.SerializeObject(value, SettingsFactory(resolver)));

		return Task.CompletedTask;
	}

	public Task<object> Deserialize(BinaryReader reader, Type valueType, IResolveProxyIds resolver, CancellationToken token)
	{
		return Task.FromResult(JsonConvert.DeserializeObject(reader.ReadString(), valueType, SettingsFactory(resolver)));
	}

	public bool CanSerialize(Type type) => true;

	public string Name { get; } = "MyJsonSerializer@1.0.0";
}
```
The `Name` property of the serializer is used to identify the correct serializer to use for IPC. A name schema pattern of `{name of serializer}@{major.minor.patch}` is recommended for versioning support where multiple versions of a serializer could be used and backwards compatibility is important.

Each method for serializing and deserializing gets an [IResolveProxyIds](https://github.com/CyAScott/AppDomainAlternative/blob/master/src/AppDomainAlternative/Serializer/IResolveProxyIds.cs) instance which should be used to resolve shared instances used for remoting between domains/processes. The remoting instance id can be used as a reference value to resolve the instance for both sides of the parent and child domain/process pair.

After creating the serializer, a resolver needs to be added to the [DomainConfiguration](https://github.com/CyAScott/AppDomainAlternative/blob/master/src/AppDomainAlternative/DomainConfiguration.cs) so a child process will know which serializer to use for IPC with the parent. This setting should be modified like the example below:

```
DomainConfiguration.SerializerResolver = name =>
{
	var match = Regex.Match(name, @"^MyJsonSerializer@(?<MAJOR>\d+)\.(?<MINOR>\d+)\.(?<PATCH>\d+)$");

	if (!match.Success ||
		!int.TryParse(match.Groups["MAJOR"].Value, out var major) ||
		!int.TryParse(match.Groups["MINOR"].Value, out var minor) ||
		!int.TryParse(match.Groups["PATCH"].Value, out var patch))
	{
		return null;//if the serializer is not found then the resolver should return null
	}

	if (major == 1)
	{
		return new MyJsonSerializer(resolver => new JsonSerializerSettings
		{
			//todo: generate serialization settings with a json converter that can serialize shared references using the resolver
		});
	}

	return null;//if the serializer is not found then the resolver should return null
};
```