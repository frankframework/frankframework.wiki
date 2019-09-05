````
<pipe name="DeleteExistingOutputFile" className="nl.nn.adapterframework.pipes.GenericMessageSendingPipe">
				<sender className="nl.nn.adapterframework.senders.FileSender"
						fileNameSessionKey="FileName"
						directory="${mft.dir}/${flow.NNX02926.out.dir}"
						actions="delete"/>

				<forward name="success" path="DeleteExistingMetaFile"/>
</pipe>
````