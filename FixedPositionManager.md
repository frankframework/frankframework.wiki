example:

			<pipe
			  name="structured.txt"
			  className="org.frankframework.batch.StreamTransformerPipe"
			>
			  <!-- first manager searches for 'start', then writes root tag -->
			  <manager
			    name="rhmRoot"
			    className="org.frankframework.batch.FixedPositionRecordHandlerManager"
			    endPosition="6"
			    initial="true">
			    <flow recordKey="Header" nextRecordHandlerManagerRef="rhmOpenDoc" recordHandlerRef="rhOpenRoot"  resultHandlerRef="result"   />
			    <flow recordKey="*"  />
			  </manager>
			  <recordHandler
			    name="rhOpenRoot"
			    className="org.frankframework.batch.RecordTransformer"
			    inputFields="6, 1, 10"
			    outputFields="string(&lt;documents&gt;)"/>
			  <!-- second manager searches for 'header', then writes open document tag -->
			  <manager
			    name="rhmOpenDoc"
			    className="org.frankframework.batch.FixedPositionRecordHandlerManager"
			    endPosition="6">
			    <flow recordKey="docid " nextRecordHandlerManagerRef="rhmBody" recordHandlerRef="rhOpenDoc"  resultHandlerRef="result"   />
			    <flow recordKey="*"  />
			  </manager>
			  <recordHandler
			    name="rhOpenDoc"
			    className="org.frankframework.batch.RecordTransformer"
			    inputFields="6, 1, 10"
			    outputFields="string(&lt;doc&gt;)"/>

			  <!-- third manager writes body lines, until a start line is found -->
			  <manager
			    name="rhmBody"
			    className="org.frankframework.batch.FixedPositionRecordHandlerManager"
			    endPosition="6">
			    <flow recordKey="body  " recordHandlerRef="rhWriteBody"  resultHandlerRef="result"   />
			    <flow recordKey="*"  />
			    <flow recordKey="Header" nextRecordHandlerManagerRef="rhmOpenDoc" recordHandlerRef="rhCloseDoc"  resultHandlerRef="result"   />
			  </manager>
			  <recordHandler
			    name="rhWriteBody"
			    className="org.frankframework.batch.RecordTransformer"
			    inputFields="6, 1, 10"
			    outputFields="string(&lt;regel&gt;);incopy(3);string(&lt;/regel&gt;)"/>
			  <recordHandler
			    name="rhCloseDoc"
			    className="org.frankframework.batch.RecordTransformer"
			    inputFields="6, 1, 10"
			    outputFields="string(&lt;/doc>)"/>
			  <resultHandler
			    name="result"
			    className="org.frankframework.batch.Result2StringWriter"
			    onCloseDocument="&lt;/doc&gt;&lt;/documents&gt;&lt;/document&gt;"/>
			  <forward name="success" path="READY" />
			</pipe>
		</pipeline>