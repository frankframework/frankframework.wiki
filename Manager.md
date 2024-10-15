				
                                <manager
					name="fundationRecordTypeManager"
					className="org.frankframework.batch.FieldPositionRecordHandlerManager"
					initial="true"
					fieldNr="1"
					separator="|">
					<flow
						recordKey="81"
						recordHandlerRef="81_transformer"
						resultHandlerRef="81_writer"/>
					<flow
						recordKey="85"
						recordHandlerRef="85_transformer"
						resultHandlerRef="85_writer"/>
				</manager>