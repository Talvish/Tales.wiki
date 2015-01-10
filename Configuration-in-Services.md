Service instances (subclasses of the `com.talvish.tales.services.Service` class in the services project) have built-in support for a `ConfigurationManager`. You can retrieve the manager using the `Service.getConfigurationManager()` method. 

If you are following the service patterns shown in the [Tales Samples repository](https://github.com/Talvish/Tales-Samples) (where the Maven pom files set the service jar's start-up class to `com.talvish.tales.services.ServiceHost`) then your service will have two sources automatically registered with the `ConfigurationManager`.

The first source is always a `MapSource` where the contents of the map come from command-line arguments that were parsed and assembled using [`ArgumentParser`](https://github.com/Talvish/Tales/blob/master/product/common/src/com/talvish/tales/parts/ArgumentParser.java) (see [javadoc](https://github.com/Talvish/Tales/blob/master/product/common/src/com/talvish/tales/parts/ArgumentParser.java)) for details).

The second source is either a `PropertyFileSource` or a `HierarchicalFileSource`. 

If a service is started with a command-line containing the single setting `-settings.file=XXX`, e.g.:

    java -jar service.jar -settings.file=config\settings.properties

then `PropertyFileSource` is used.

If a service is started using the three settings `-settings.file=XXX -settings.profile=YYY -settings.block=ZZZ`, e.g.:

    java -jar service.jar -settings.file=config\settings.json -settings.profile=production -settings.block=service_name

then `HierarchicalFileSource` is used. 

The key point is that the first source is the command-line, meaning **any setting from any source can be overridden using command-line arguments**, which can be very convenient during debugging or testing.

*Note:* If you create your own source and register it with your service's `ConfigurationManager` your source will be the third in line when settings are retrieved unless you customize how your service starts (meaning you create your own [`ServiceHost`](https://github.com/Talvish/Tales/blob/master/product/services/src/com/talvish/tales/services/ServiceHost.java)).

### The `config` contract
`Service` instances have a set of well known administrative contracts. One of those contracts allows you to dump the configuration settings used by the service. It doesn't dump a comprehensive list of settings from all the registered sources but returns ONLY those settings that have been requested by the service at the time of the contract call. The contract also indicates which source was used for each setting. This can help with debugging issues or detecting settings that are no longer in use.

A sample request to the configuration contract looks like this:

    http://localhost:5000/service/configuration?version=20111005

A partial response looks like this:

	{
	  "return": {
		"name": "service_id_service",
		"settings": [
		  {
			"name": "settings.file",
			"value": "config\\settings.json",
			"source": "command-line"
		  },
		  {
			"name": "settings.profile",
			"value": "development",
			"source": "command-line"
		  },
		  {
			"name": "settings.block",
			"value": "sample_service",
			"source": "command-line"
		  },
		  {
			"name": "service.type",
			"value": "com.talvish.tales.samples.SampleService",
			"source": "[config\\settings.json].[base].[sample_service]"
		  },
		  {
			"name": "service.interfaces",
			"value": "internal",
			"source": "[config\\settings.json].[base].[networking_interfaces]"
		  },
		  {
			"name": "service.interfaces.internal.type",
			"value": "com.talvish.tales.services.http.HttpInterface",
			"source": "[config\\settings.json].[base].[networking_interfaces]"
		  },
		  {
			"name": "service.interfaces.internal.endpoints",
			"value": "http://*:7000",
			"source": "[config\\settings.json].[development].[sample_service]"
		  },
		  {
			"name": "service.interfaces.internal.enable_header_overrides",
			"value": "false",
			"source": "default-value"
		  },
		  {
			"name": "service.http_connectors",
			"value": "standard",
			"source": "[config\\settings.json].[base].[networking_connectors]"
		  },
		  {
			"name": "service.http_connectors.standard.selectors",
			"value": "",
			"source": "default-value"
		  },
		  {
			"name": "service.interfaces.admin.endpoints",
			"value": "http://*:5000",
			"source": "[config\\settings.json].[development].[sample_service]"
		  }
		]
	  },
	  "status": {
		"code": "OPERATION_COMPLETED"
	  },
	  "operation": {
		"request_id": "0e935a73-1e7f-48a7-82a9-b41435432f52",
		"elapsed_time": 7.945266999999999
	  }
	}

This output demonstrates the use of different sources for settings including the command-line, `HierarchicalFileSource` (using the format `[FILE].[PROFILE].[BLOCK]`, e.g. `[config\\settings.json].[development].[sample_service]`) and even default values.