This page contains the following tips to help you test and debug your Tales-enabled project:
* Overriding HTTP headers
* Overriding configuration settings via the command-line
* Service HTTP user agents are informative

###Overriding HTTP headers
Production systems commonly rely on the value of HTTP headers for part of their work (e.g. using IP addresses to determine geolocation). This can make it difficult to test and debug. 

Tales, when configured correctly, allows you to override headers. This ability isn't on by default due to the potential for security issues but there are two options for turning it on.

#####Configuration files
You can place an interface configuration setting into your configuration file. For example, if your interface is called `public` you can add the setting `service.interfaces.public.enable_header_overrides` and set the value to `true`.

#####Code
If you prefer, you can add code to your service's `onStart` instead. For example:

	public class SimpleService extends Service {
		public SimpleService( ) {
			super( "simple_service", "Simple Service", "A simple service." );
		}
		@Override
		protected void onStart() {
			super.onStart();
			this.getInterfaceManager().getInterface( "public", HttpInterface.class ).bind( new EnableHeaderOverridesFilter( ), "/" );
			// more registration here
		}
	}
  
  
In either case, once this is done you can override any header using a query string parameter. The format for the query string parameter is:

    override.header.HEADERNAME=XXXX

where `HEADERNAME` is the name of header to override and `XXXX` is the value to give the header.

For example, if HTTP requests flow through a proxy and you want to force a particular IP address to appear as the source of a request, your URL will look something like:

	http://localhost:7000/contract/call?version=20111005&override.header.X-Forwarded-For=66.21.12.1
	
###Overriding configuration settings via the command-line
As described in the [configuration services wiki page](https://github.com/Talvish/Tales/wiki/Configuration-in-Services), when your service uses the default `ServiceHost` you can use the command-line to override or set any configuration setting. 

Using the header override as an example, the following will start a service that allows header overrides on the internal interface (without changing the configuration file):

	java -jar service.jar -settings.file=config\settings.json -settings.profile=production -settings.block=service_name -service.interfaces.public.enable_header_overrides=true

Command-line overrides provide a convenient way to test changes to the configuration or to temporarily change how a service behaves for the purpose of testing or debugging.

###Service HTTP user agents are informative
Tales `Service` instances automatically generate informative user agents for themselves and given the user agent's shape can help find differences in deployed versions of services, your environment and Tales. The user agents have the following pattern:

    SERVICE_NAME/SERVICE_VERSION (ENV_DETAILS) tales/TALES_VERSION

where `SERVICE_NAME` is the canonical service name as given in the constructor of your service, `SERVICE_VERSION` is the version of your service (Tales attempts to extract the version from the containing jar manifest file, which should be there if you are following the patterns in the [Tales Samples repository](https://github.com/Talvish/Tales-Samples)), `ENV_DETAILS` contain details about the OS and hardware and `TALES_VERSION` is the version of Tales used by the service.

Here is an example user agent:

    test_service/0.0.1-SNAPSHOT (Windows 8.1/6.3; amd64) tales/1.6.6-SNAPSHOT

The user agent can be retrieved using the `Service.getUserAgent()` method and it is highly recommended that you pass the user agent to any HTTP endpoint you are communicating with. If you are using the Tales client code to talk to other Tales services the user agent is one of the client constructor parameters.

Tales services dump the user agent for every request made to them as `INFO` level log lines.

###Additional tips
The following are some tips I'd like to flush out in the future:
* Using the config contract to verify your configuration
* Using the status contract to monitor service execution
* Temporarily setting the acceptable HTTP verbs on resources contracts to include GET so that the contract method can be run from a browser.
* Using the `override.response.readability=HUMAN` query string parameter to ease the reading of services responses
* The log files contain a treasure trove of information (try `INFO` level logging)
