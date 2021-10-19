1. there is no inline replace in notebook, unlike synapse
2. usability is not as guided as synapse (e.g. to consume parquet files from ADLS, there is no guided UI)
3. driver selection for cluster setup is more flexible for databricks vs synapse, but alot of configuration can only be done without UI
4. using sql, external table creation with partitions still require 'recover partitions'
5. inline monitoring of stages of spark job gives a developer easier access to troubleshoot, not so much for an analyst