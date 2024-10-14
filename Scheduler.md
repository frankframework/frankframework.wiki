Scheduler example:

	<Scheduler>
		<SendMessageJob name="Trigger_NotifyActivityExtractUpdate_1"
						cronExpression="${NotifyActivityExtractUpdate_1.starter.cron}"
						javaListener="NotifyActivityExtractUpdate_1"
						description="Trigger NotifyActivityExtractUpdate_1 hourly"
						message="&lt;dummy/&gt;">
						<locker
							objectId="Trigger_NotifyActivityExtractUpdate_1"/>
		</SendMessageJob>
	</Scheduler>	

look here for job information:
https://frankdoc.frankframework.org/#/All/SendMessageJob