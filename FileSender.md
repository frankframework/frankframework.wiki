````
<SenderPipe name="DeleteExistingOutputFile">
				<LocalFileSystemSender
						fileNameSessionKey="FileName"
						directory="${mft.dir}/${flow.NNX02926.out.dir}"
						actions="delete"/>

				<Forward name="success" path="DeleteExistingMetaFile"/>
</SenderPipe>
````