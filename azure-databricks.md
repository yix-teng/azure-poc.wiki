1. there is no inline replace in notebook, unlike synapse
2. usability is not as guided as synapse (e.g. to consume parquet files from ADLS, there is no guided UI)
3. driver selection for cluster setup is more flexible for databricks vs synapse, but alot of configuration can only be done without UI
4. using sql, external table creation with partitions still require 'recover partitions'
5. inline monitoring of stages of spark job gives a developer easier access to troubleshoot, not so much for an analyst
6. will be testing autosave ()
7. inline visualsiation (using some libraries and see which is beteR)
8. read more! adb SQL endpoints, no need active cluster? costing?
9. how to connect to adb sql endpoints and test?
10. synapse deticated pool sql request logs are purged whenever we stop the instace!!!
11. [Microsoft][ODBC Driver 17 for SQL Server][SQL Server]Error 0x27 - Could not allocate tempdb space while transferring data from one distribution to another. See 'https://aka.ms/monitor-temp-db' for assistance.
