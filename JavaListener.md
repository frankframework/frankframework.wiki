

	<Adapter name="adaptername">
		<Receiver name="JavaListenername">
			<JavaListener name="JavaListenername"/>
		</Receiver>
		<Pipeline firstPipe="Send">
			<SenderPipe name="Send">
				<MessageStoreSender
					slotId="${instance.name}/TestMessageStore"
					onlyStoreWhenMessageIdUnique="false"
				/>
			</SenderPipe>
		</Pipeline>
	</Adapter>