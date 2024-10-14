for input/output see attached files:

<pre>			
&lt;pipe
				name=&quot;bcb.txt&quot;
				className=&quot;org.frankframework.batch.StreamTransformerPipe&quot;&gt;
				&lt;manager
					name=&quot;fundationRecordTypeManager&quot;
					className=&quot;org.frankframework.batch.FieldPositionRecordHandlerManager&quot;
					initial=&quot;true&quot;
					fieldNr=&quot;1&quot;
					separator=&quot;|&quot;&gt;
					&lt;flow
						recordKey=&quot;81&quot;
						recordHandlerRef=&quot;81_transformer&quot;
						resultHandlerRef=&quot;81_writer&quot;/&gt;
					&lt;flow
						recordKey=&quot;85&quot;
						recordHandlerRef=&quot;85_transformer&quot;
						resultHandlerRef=&quot;85_writer&quot;/&gt;
				&lt;/manager&gt;
				&lt;recordHandler
					name=&quot;81_transformer&quot;
					className=&quot;org.frankframework.batch.RecordTransformer&quot;
					inputSeparator=&quot;|&quot;
					recordIdentifyingFields=&quot;2&quot;&gt;
					&lt;child
						description=&quot;recordsoort&quot;
						className=&quot;org.frankframework.batch.OutputfieldsPart&quot;
						value=&quot;string(81);&quot;/&gt;
					&lt;child
						description=&quot;journaalpostkop gegevens&quot;
						className=&quot;org.frankframework.batch.OutputfieldsPart&quot;
						value=&quot;string(001000); indate(2,yyMMdd,0yyyy0MM0dd);&quot;/&gt;
				&lt;/recordHandler&gt;
				&lt;recordHandler
					name=&quot;85_transformer&quot;
					className=&quot;org.frankframework.batch.RecordTransformer&quot;
					inputSeparator=&quot;|&quot;
					recordIdentifyingFields=&quot;2&quot;&gt;
					&lt;child
						description=&quot;recordsoort&quot;
						className=&quot;org.frankframework.batch.OutputfieldsPart&quot;
						value=&quot;string(85);&quot;/&gt;
					&lt;child
						description=&quot;journaalpostkop gegevens&quot;
						className=&quot;org.frankframework.batch.OutputfieldsPart&quot;
						value=&quot;string(001095); indate(2,yyMMdd,yyyy0MM0dd);&quot;/&gt;
				&lt;/recordHandler&gt;
				&lt;resultHandler
					name=&quot;81_writer&quot;
					className=&quot;org.frankframework.batch.Result2StringWriter&quot;
					onOpenBlock=&quot;AA&quot;
					onCloseBlock=&quot;ZZ&quot;/&gt;
				&lt;resultHandler
					name=&quot;85_writer&quot;
					className=&quot;org.frankframework.batch.Result2StringWriter&quot;
					onOpenBlock=&quot;AA&quot;
					onCloseBlock=&quot;ZZ&quot;/&gt;
				&lt;forward name=&quot;success&quot; path=&quot;READY&quot;/&gt;
			&lt;/pipe&gt;
</pre>

[fund2bcb_85.txt](https://github.com/user-attachments/files/17363777/fund2bcb_85.txt)
[fund2bcb_85_result.txt](https://github.com/user-attachments/files/17363778/fund2bcb_85_result.txt)
