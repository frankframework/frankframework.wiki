delete a file:
			<SenderPipe name="SenderPipe"
				  getInputFromFixedValue="zip/recreated.zip">
				  <LocalFileSystemSender name="localfilesender"
						  action="delete"
						  root="${testdata.dir}">
				  </LocalFileSystemSender>
				  <forward name="success" path="RemoveZipDirectory"/>
			</SenderPipe>


example with iterator:

			<ForEachChildElementPipe name="IterateActions" ignoreExceptions="true" elementXPathExpression="manageFileSystemREQ/*">
				<LocalFileSystemSender name="IterateInputAction">                    
					<Param name="action" xpathExpression="local-name(*)" />
					<Param name="inputFolder" xpathExpression="*/inputFolder" />
					<Param name="destination" xpathExpression="*/destination" />
					<Param name="filename" xpathExpression="*/filename" />
					<Param name="contents" xpathExpression="*/contents" />
					<Param name="file" xpathExpression="*/file" />
				</LocalFileSystemSender>
				<Forward name="success" path="ManageFileSystemRLY" />
			</ForEachChildElementPipe>