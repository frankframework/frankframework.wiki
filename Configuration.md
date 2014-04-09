# Setting up a watched directory for Adapters

Normally all adapters are read from the Configuration.xml. You can however also specify a directory on the file system that will be watched for adapter configurations.  You can do this by adding a setting like this in your` AppConstants.properties`

`adapterServiceWatchedDirectory=/Users/michiel/ibis/Ibis4VoorbeeldWEB/WebContent/WEB-INF/classes/adapters`

Every file in this directory which name ends in '.xml' will be read and interpreted as (a set of) adapter(s).

E.g.:
```xml
	<adapter name="HelloWorld3" description="Little example">
		<receiver className="nl.nn.adapterframework.receivers.GenericReceiver" name="HelloWorld3">
			<listener className="nl.nn.adapterframework.receivers.JavaListener" name="HelloWorld3"/>
		</receiver>
		<pipeline firstPipe="HelloWorld3">
			<exits>
				<exit path="EXIT" state="success"/>
			</exits>
			<pipe name="HelloWorld3" className="nl.nn.adapterframework.pipes.FixedResult" returnString="Hello World">
				<forward name="success" path="EXIT"/>
			</pipe>
		</pipeline>
	</adapter>
```
It's also possible to collect a few adapters in a file:
```xml
<ibis>
  <adapter>
  </adapter>
  <adapter>
   ...
  </adapter>
</ibis>