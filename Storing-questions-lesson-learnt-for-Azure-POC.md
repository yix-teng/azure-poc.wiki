1. Synapse-Serverless

# Questions
* what is the usage of Interactive authoring? Had to enable this during sourcing of data into synpase workspace via the Data Copy Tool.
* how often does Cost analysis get updated?
* for synapse serverless sql , how are data been processed? are they stored in memory or on disk as well?
* how to restrict users from creating/configuring Apache Spark pool? or at code level?
* why always get AVAILABLE_WORKSPACE_CAPACITY_EXCEEDED error?
* synpase spark pool often times get stuck running when there is an error with the script. why is that so? how to prevent?
* External table 'tpcdb.dbo.catalog_page' is not accessible because content of directory cannot be listed., for sql scripts.
* synpase can use sql scripts to query spark managed tables, but not spark views?
* synpase can use sql scripts to query spark unmanaged tables?
* synpase can use sql scripts to query parquet files from another container?
* can't tell from the synpase data integration tool which field is causing the error? when trying to load the data, alot of errors, but can't tell which field is giving the issue.
*when loading using copy into command, the parquet partition fields are empty

# Findings
* serverless cannot store data in synpase, hence can only query external tables *
* ADLS ACL must be given at container level first, then add read at file file
[https://docs.microsoft.com/en-us/azure/synapse-analytics/sql/resources-self-help-sql-on-demand#query-fails-because-file-cannot-be-opened](https://docs.microsoft.com/en-us/azure/synapse-analytics/sql/resources-self-help-sql-on-demand#query-fails-because-file-cannot-be-opened)

* need to use tags to quantify the cost
* synapse analytics IDE not developer friendly, need to refresh when connections are created. 
* tagging happens only at service level, hence if want to test in parallel, then have to create separate services to test at the same time. 
* for a cold spark cluster, it would take up to 5 mins to create the spark cluster in synpase

**serverless sql
* partitioned file set cannot be referenced using external tables (no Folder partition elimination)
* partitioned file set cannot be referenced using external views (no Folder partition elimination)
* Native external type is not GA for many areas


**deticated sql pool (400DWU)
* took 26 mins to load 5GB TPC data into internal tables*
* Best approach to load data with partitions is via the PIPELINE feature*  
* approach to use SAS: https://dwgeek.com/create-external-tables-in-azure-synapse-analytics.html/
* partitioned file set cannot be referenced using external tables (no Folder partition elimination)
* no external view concepts

**synapse spark pool**
* always considered serverless and can be scaled based on configuration
* spark 3.1 (python3.8, delta_lake 1.0) is still under preview , spark 2.4 (python3.6, delta_lake 0.6) is default
[CREATE TABLE USING delta is not supported by Spark before 3.0.0 and Delta Lake before 0.7.0.](https://stackoverflow.com/questions/59546516/how-to-create-table-using-delta-with-spark-2-4-4)
* spark is always serverless, hence the first call to create session will take very long
* Best practice, requires users to stop the notebook session, if not it'll be the idle connection timeout settings

**SPARK**

[apache-spark-performance](https://docs.microsoft.com/en-us/azure/synapse-analytics/spark/apache-spark-performance)

# Approach
* for each test case, to create individual cluster and tag it to the test case, then stop it and give teams the scripts to run.
* then run the SQL queries to get the timing and use that to multiply by the pricing of synapse service to get the estimated cost.


**Synapse vs Deltabrick**
* Pros
* Synapse have Pipeline integration and allows for data preparation by end-users with a mature secheduler and monitor (but don't have provisions for calendar runs

* 




# Code Snips

**Converting CSV to parquet**

`import pandas as pd`

`df = pd.read_csv('/mnt/Data/ubuntu-link/Downloads/mockdata/customer_100k.csv')`

`df.to_parquet('output.parquet')`

**steps to install sqlcmd on ubuntu vm**

`curl https://packages.microsoft.com/keys/microsoft.asc | sudo apt-key add -`

`curl https://packages.microsoft.com/config/ubuntu/16.04/prod.list | sudo tee /etc/apt/sources.list.d/msprod.list`

`sudo apt-get update `

`sudo apt-get install mssql-tools unixodbc-dev`

`wget http://archive.ubuntu.com/ubuntu/pool/main/g/glibc/multiarch-support_2.27-3ubuntu1.4_amd64.deb`

`sudo apt-get install ./multiarch-support_2.27-3ubuntu1.4_amd64.deb`

`sudo apt-get install mssql-tools unixodbc-dev`

`echo 'export PATH="$PATH:/opt/mssql-tools/bin"' >> ~/.bash_profile`

`echo 'export PATH="$PATH:/opt/mssql-tools/bin"' >> ~/.bashrc`

`source ~/.bashrc`


*TODO*
1. write up on the lessons learnt from synapse on blog