1. Synapse-Serverless

# Questions
* what is the usage of Interactive authoring? Had to enable this during sourcing of data into synpase workspace via the Data Copy Tool.
* how often does Cost analysis get updated?
* for synapse serverless sql , how are data been processed? are they stored in memory or on disk as well?

# Findings
* serverless cannot store data in synpase, hence can only query external tables *
* ADLS ACL must be given at container level first, then add read at file file
[https://docs.microsoft.com/en-us/azure/synapse-analytics/sql/resources-self-help-sql-on-demand#query-fails-because-file-cannot-be-opened](https://docs.microsoft.com/en-us/azure/synapse-analytics/sql/resources-self-help-sql-on-demand#query-fails-because-file-cannot-be-opened)

* need to use tags to quantify the cost
* synapse analytics IDE not developer friendly, need to refresh when connections are created. 
* tagging happens only at service level, hence if want to test in parallel, then have to create separate services to test at the same time. 


**synapse spark pool**
* always considered serverless and can be scaled based on configuration
* spark 3.1 (python3.8, delta_lake 1.0) is still under preview , spark 2.4 (python3.6, delta_lake 0.6) is default
* spark is always serverless, hence the first call to create session will take very long
* Best practice, requires users to stop the notebook session, if not it'll be the idle connection timeout settings

# Code Snips

**Converting CSV to parquet**

`import pandas as pd`

`df = pd.read_csv('/mnt/Data/ubuntu-link/Downloads/mockdata/customer_100k.csv')`

`df.to_parquet('output.parquet')`




