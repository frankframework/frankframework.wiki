Can be used to load jobs from the database dynamically, for example to call an adapter with a message containing a batchnumber to start a certain batch of documents.

The DB tables which the jobs are stored in looks like this:
<pre>
CREATE TABLE IBISSCHEDULES
(
  JOBNAME VARCHAR2(256) NOT NULL, 
  JOBGROUP VARCHAR2(256) NOT NULL, 
  ADAPTER VARCHAR2(256) NOT NULL, 
  RECEIVER VARCHAR2(256) NOT NULL, 
  CRON VARCHAR2(100), 
  EXECUTIONINTERVAL INTEGER, 
  MESSAGE CLOB, 
  LOCKER NUMBER(1) DEFAULT 0 NOT NULL, 
  LOCK_KEY VARCHAR2(100), 
  CREATED_ON TIMESTAMP, 
  BY_USER VARCHAR2(32),
  DESCRIPTION VARCHAR2(255),
  CONSTRAINT PK_IBISSCHEDULES PRIMARY KEY (JOBNAME, JOBGROUP)
)
</pre>
example query to insert a job into the DB:

<pre>
INSERT INTO IBISSCHEDULES (JOBNAME, JOBGROUP, ADAPTER, RECEIVER, CRON, MESSAGE)
VALUES ('jobname', 'Example1a' ,'AdapterName' , 'ReceiverName', '0 0 0/1 ? * * *', '14')
</pre>


job example(this job schedules the time for reading the inserted jobs from the IBISSCHEDULES table:

	<Scheduler>
		<LoadDatabaseSchedulesJob name="test"
						jobGroup="Adapter1a"
						cronExpression="0 0 0/1 ? * * *">
						<locker
						objectId="testlock"/>
		</LoadDatabaseSchedulesJob>
	</Scheduler>

