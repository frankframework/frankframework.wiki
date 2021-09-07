# Explanation
The FixedResultPipe is a pipe that returns a fixed result, with a few extra options. It's function is to determine the value that is to be returned. There are several ways it determines the initial result:

* 'returnString' attribute can be used to simply return a string.
* 'filename' attribute can be used to return the contents of the specified file. This can be combined with the 'lookupAtRuntime' attribute, which when set to true, ensures that the file contents will be retrieved when the pipe is run, instead of when the adapter starts up.
* 'filenameSessionKey' attribute can be used to return the contents of the file specified in the sessionKey.

After it has determined it's initial result, there are a few additional operation that can be executed on said value:

* Any parameters added to the pipe will be used to replace parts of the value. For example: `<Param name="example" value="exampleReplacement"/>` will replace any occurrence of `${example}` with `exampleReplacement`. This behavior can also be tweaked, by setting the attribute **replaceFixedParams** to true. In that case, any occurrence of `example` will be replaced with `exampleReplacement`, so the `${` and `}` aren't needed.
* **substituteVars** can be set to true to replace variables using the variable name in between `${` and `}`. This will first search for the variables in the system properties, then in the pipeline sessionKeys and finally in the application properties. This is similar to parameter replacement as described above, but this is 'data-driven', meaning it will search in the input value for any variable references and search for the variable, whereas parameter replacement works the other way around, going through the given parameters, searching the input value for occurrences of that specific parameter and replacing them. Because we don't want to find the parameter references when we're replacing variable references, the pipe replaces the parameter references first and then does the variable references.
* Finally, the 'styleSheetName' attribute can be used to specify a stylesheet to be applied to the return value.

# Examples
The following is a simple example for using the FixedResultPipe that will return the string "Hello World":
<pre>
&lt;FixedResultPipe name="HelloWorld"
    returnString="Hello World"
    &gt;
    &lt;forward name="success" path="EXIT"/&gt;
&lt;/FixedResultPipe&gt;
</pre>

The following example gets the result from a file uses Params to replace parts of the result:
<pre>
&lt;FixedResultPipe name="ReturnFromFile"
    filename="ReturnFromFile/result.txt"
    &gt;
    &lt;Param name="name" sessionKey="exampleSessionKey"/&gt;
    &lt;Param name="type" value="exampleType"/&gt;
    &lt;forward name="success" path="EXIT"/&gt;
&lt;/FixedResultPipe&gt;
</pre>

The following example gets the result from a file uses Params to replace parts of the result, it also uses "replaceFixedParams" and "lookupAtRuntime":
<pre>
&lt;FixedResultPipe name="ReturnFromFile"
    filename="ReturnFromFile/result.txt"
    replaceFixedParams="true"
    lookupAtRuntime="true"
    &gt;
    &lt;Param name="name" sessionKey="exampleSessionKey"/&gt;
    &lt;Param name="type" value="exampleType"/&gt;
    &lt;forward name="success" path="EXIT"/&gt;
&lt;/FixedResultPipe&gt;
</pre>


The following example gets the result from a file specified in a sessionKey and uses substituteVars to replace parts of the result:
<pre>
&lt;FixedResultPipe name="ReturnFromFileSessionKey"
    filenameSessionKey="filename"
    substituteVars="true"
    &gt;
    &lt;forward name="success" path="EXIT"/&gt;
&lt;/FixedResultPipe&gt;
</pre>

The following example shows that it is possible to use multiple extra functionalities at the same time. It gets the result from a file specified in a sessionKey, uses Params to replace parts of it (also, "replaceFixedParams" is set to true), it uses substituteVars to replace any variables left, and finally applies a stylesheet to the result before returning it:
<pre>
&lt;FixedResultPipe name="MultipleFunctionalities"
    filenameSessionKey="filename"
    replaceFixedParams="true"
    substituteVars="true"
    styleSheetName="MultipleFunctionalities/formatResult.xsl"
    &gt;
	&lt;Param name="exampleVariable1" value="Frank is great!"/&gt;
	&lt;Param name="exampleVariable2" value="This is so much fun!"/&gt;
    &lt;forward name="success" path="EXIT"/&gt;
&lt;/FixedResultPipe&gt;
</pre>