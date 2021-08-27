1. Synapse-Serverless

# Questions
* what is the usage of Interactive authoring? Had to enable this during sourcing of data into synpase workspace via the Data Copy Tool.
* how often does Cost analysis get updated?

# Findings
* serverless cannot store data, hence can only query external
* ADLS ACL must be given at container level first, then add read at file file
[https://docs.microsoft.com/en-us/azure/synapse-analytics/sql/resources-self-help-sql-on-demand#query-fails-because-file-cannot-be-opened](https://docs.microsoft.com/en-us/azure/synapse-analytics/sql/resources-self-help-sql-on-demand#query-fails-because-file-cannot-be-opened)

* need to use tags to quantify the cost
* synapse analytics IDE not developer friendly, need to refresh when connections are created. 
* tagging happens only at service level, hence if want to test in parallel, then have to create separate services to test at the same time. 




`-- This is auto-generated code`
`SELECT`
    `customer.id`
`FROM`
    `OPENROWSET(`
        `BULK 'https://scbpocdev.dfs.core.windows.net/sqlservlessinternalselfmanaged/account.parquet',`
        `FORMAT='PARQUET'`
    `) AS account`
    `JOIN`
    `OPENROWSET(`
        `BULK 'https://scbpocdev.dfs.core.windows.net/sqlservlessinternalselfmanaged/customer.parquet',`
        `FORMAT='PARQUET'`
    `) AS customer`
    `on account.customer_id = customer.id`





`import pandas as pd`
`df = pd.read_csv('/mnt/Data/ubuntu-link/Downloads/mockdata/customer_100k.csv')`
`df.to_parquet('output.parquet')`




