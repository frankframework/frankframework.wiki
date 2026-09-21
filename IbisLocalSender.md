The following is a simple example configuration for using the IbisLocalSender:

	<SenderPipe
		name="Call ExceptionPipe">
		<IbisLocalSender

			javaListener="ExceptionPipe"/>
		<Forward name="success" path="Echo"/>
		<Forward name="exception" path="Echo"/>
	</SenderPipe>

	<!-- The sender is used to call and execute the adapter called ExceptionPipe -->
You can send information to the subadapter by using params. The values of the paramaters will be available as sessionkeys under the name of the respective Parameters.

			<SenderPipe name="SenderPipe ">
				<IbisLocalSender javaListener="javaListener" >
					<Param name="Param1" sessionKey="Param1"/>
					<Param name="Param1" value="Param2"/>
				</IbisLocalSender>
			</SenderPipe>