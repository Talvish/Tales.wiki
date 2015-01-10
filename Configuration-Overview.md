Since Tales is a framework, not a service, Tales doesn't provide a way to manage and deploy settings (though could use something that does). Instead Tales provides a set of APIs that allow apps and services to retrieve settings. 

There are two major components in the configuration system, `com.talvish.tales.system.configuration.ConfigurationManager` and `com.talvish.tales.system.configuration.ConfigurationSource`.

The `ConfigurationManager` is the main entry point to get settings. It has methods to retrieve settings as simple types (e.g. string, integer, float, etc) and collections of simple types (e.g. lists / maps of string, integer, float, etc).

For every type there are two methods. For example:

    public Long getLongValue( String theName ) {...}
    public Long getLongValue( String theName, Long theDefault ) {...}

The first method attempts to retrieve the named setting but if the setting cannot be found a `ConfigurationException` is thrown. 
The second method also attempts to retrieve the setting BUT if the setting cannot be found the default is returned.

`ConfigurationSource` represents the actual source of configuration settings served by the `ConfigurationManager`. `ConfigurationSource` is also the main mechanism for extension (i.e. you can create your own sources).

`ConfigurationSource` instances are registered with the `ConfigurationManager` during `ConfigurationManager` construction or via the `ConfigurationManager.addSource` method. More than one source can be registered and when the `ConfigurationManager` attempts to retrieve a setting it iterates through the sources in the order of registration until it finds the requested setting.

Tales comes with three sources:

* `MapSource` - A simple wrapper around an instance of `Map<String,String>`
* `PropertyFileSource` - A wrapper for Java property files
* `HierarchicalFileSource` - A sophisticated source that ultimately loads settings from a json-based file. Details about this source type will be documented.

All three source types assume the setting values have the same underlying shape. They assume the values start as strings and the strings get translated to the requested type. While the simple type strings are straightforward, the collections are a bit more interesting.

For lists, the underlying strings are expected to be comma separated values, e.g.:

    this is one list element, this is another list element

For maps, the underlying strings must be a series of map entries wrapped in square brackets with a comma separating the map entry's name from the value, e.g.:

    [name1,here is a name1 value] [name2,here is the name2 value]

###A few more details
* The `ConfigurationManager` caches settings. The first request for a setting will find the setting amongst the sources and then the `ConfigurationManager` caches it. Subsequent requests for the setting will return the cached result only.
* As mentioned, the underlying setting data expected by the source types Tales provides is a string. The first request, based on the type requested (e.g. string, integer etc.), binds the setting to that type. The underlying setting value is converted to the correct type and if the data cannot be converted correctly a `ConfigurationException` is thrown. Since the setting is cached, once a setting has been loaded and cached a `ConfigurationException` is thrown if the setting is requested again but for a different type.
* To aid debugging, the `ConfigurationManager` tracks which source provided the setting and tracks how many times a setting was requested. The `ConfigurationManager.getLoadSetting(..)` and `ConfigurationManager.getAllLoadedSettings()` will retrieve the information.

###Creating your own `ConfigurationSource`
The current recommendation is to look at the source code for the three source types Tales includes. 