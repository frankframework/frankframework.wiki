Convert a single line to XML. You can use this if you receive a single line from a iteratorsender that calls the subadapter this pipe is located in.
As there is no header in this case, fileContainsHeader is set to false. A line with 3 values will have 3 fieldnames as defined in the fieldNames property

<pre>			
&lt;CsvParserPipe name=&quot;SingleLineToXML&quot;
	fieldSeparator=&quot;;&quot;
	fileContainsHeader=&quot;false&quot;
	prettyPrint=&quot;true&quot;
	fieldNames=&quot;header1,header2,header3,&quot;&gt;
	&lt;Forward name=&quot;success&quot; path=&quot;NextPipe&quot;/&gt;
&lt;/CsvParserPipe&gt;
</pre>

Convert an entire file wich contains a headerline. XML field names will be taken from the headerline.
IF there is no headerline you can set fileContainsHeader to false and use property fieldNames to define your own.

<pre>
&lt;CsvParserPipe name=&quot;ParseCSVtoXML&quot;
	fieldSeparator=&quot;;&quot;&gt;
	&lt;forward name=&quot;success&quot; path=&quot;NextPipe&quot;/&gt;
&lt;/CsvParserPipe&gt;
</pre>