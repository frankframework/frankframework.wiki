Wrap a message:
			
<pre>	
&lt;ApiSoapOutputWrapper 
outputNamespace=&quot;http://api.nn.nl/HelloWorld&quot; 
root=&quot;HelloWorld_Response&quot;&gt;
&lt;forward name=&quot;failure&quot; path=&quot;OutputValidatorFailure&quot; /&gt;
&lt;/ApiSoapOutputWrapper &gt;
</pre>	
unwrap a message
			
<pre>	
&lt;ApiSoapOutputWrapper 
direction=&quot;unwrap&quot;&gt;
&lt;forward name=&quot;failure&quot; path=&quot;OutputValidatorFailure&quot; /&gt;
&lt;/ApiSoapOutputWrapper &gt;
</pre>	