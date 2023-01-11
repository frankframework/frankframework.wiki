<SenderPipe name="readfiletest">
				<AmazonS3Sender name="readfiletestsender" 
					action="read"
					clientRegion="eu-west-1"
					accessKey="${aws_3s_case_accesskey}"
					secretKey="${aws_s3_case_secretkey}"
					bucketName="salesforce-case-test">
					<Param name="filename" sessionKey="filename"/>
				</AmazonS3Sender>
				<Forward name="success" path="ParseCsvFile" />
			</SenderPipe>