# Configuration ClassLoaders

Each configuration within the framework uses it's own ClassLoader. These ClassLoaders allow you to specify different locations for your configuration's source-code. The default ClassLoader is the [[WebAppClassLoader]], which will use the default src/main/resources (aka WebApp) folder to search for configuration files. In order to use a different ClassLoader you need to specify this using following property; `configurations.<configration-name>.classLoaderType=<classloader-type>`. 

## ClassLoader properties
Some ClassLoader take additional properties, these properties have to be specified in the following format:
`configurations.<configration-name>.<property-name>=<value>`.

An example of such property is the directory for the [[DirectoryClassLoader]]: `configurations.myconfiguration.directory=C:/configurations/myconfiguration`.

### Report Level
One of the default ClassLoader properties is the reportLevel. During the initialization period of the ClassLoader all events, according to the set reportLevel, will be displayed in the console. There are 4 different report levels; _DEBUG_, _INFO_, _WARN_ and _ERROR_. 


### Inheritance
ClassLoaders can also inherit resources and properties from other ClassLoaders. This is done via the following property: `configurations.<configration-name>.parentConfig=<configration-name>`. 

> NOTE: that the parent configuration has to load before any 'child' configurations can load.


# Further reading
* [[WebAppClassLoader]]
* [[DirectoryClassLoader]]
* [[DatabaseClassLoader]]
* [[JarFileClassLoader]]
* [[ServiceClassLoader]]
* [[DummyClassLoader]]