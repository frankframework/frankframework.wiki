# Explanation
The FixedResultPipe is a pipe that returns a fixed result, with a few extra options. It's main function is to retrieve the value that is to be returned. There are several ways it can do this:
* 'returnString' attribute can be used to simply return a string.
* 'filename' attribute can be used to return the contents of the specified file. This can be combined with the 'lookupAtRuntime' attribute, which when set to true, ensures that the file contents will be retrieved when the pipe is run, instead of when the adapter starts up.
* 'filenameSessionKey' attribute can be used to return the contents of the file specified in the sessionKey.

After it has determined it's initial value, there are a few additional operation that can be executed on said value:
* Any parameters added to the pipe will be used to replace parts of the value. For example: `<Param name="example" value="exampleReplacement"/>` will replace any occurrence of `${example}` in the value with `exampleReplacement`. This behavior can also be tweaked, by setting attribute 'replaceFixedParams' to true. In that case, any occurrence of 1 `example` will be replaced with `exampleReplacement`, so the `${` and `}` aren't needed.
* 'substituteVars' can be set to true to replace variables using the variable name in between '${' and '}'. This will first search in the system properties, then in the pipeline sessionKeys and finally in the application properties. This is similar to parameter replacement as described above, but this is 'data-driven', meaning it will search in the value for any variable references and search for the variable, whereas parameter replacement works the other way around, going through the given parameters, searching the input for occurrences of that specific parameter and replacing them. Because we don't want to find the parameter references when we're replacing variable references, the pipe replaces the parameter references first and then does the variable references.
* Finally, the 'styleSheetName' attribute can be used to apply the specified stylesheet on the return value.

# Examples
The following is a simple example for using the FixedResultPipe that will return the string "Hello World":

	<pipe
		name="HelloWorld"
		className="nl.nn.adapterframework.pipes.FixedResult"
		returnString="Hello World"
		>
		<forward name="success" path="EXIT"/>
	</pipe>

