# findings
* when creating external spark tables with partitions, RECOVER PARTITIONS commands are required to recover the parititons. Else those tables will also return 0 records.
* only have 2 executors and max 3 with the small size (4vcpu)...to check with prasanna
* number of executors that can be submitted for a synpase spark cluster is very restricted (check with prasanna what is the stndard practice for this)
* after the notebook runs after a couple of hours, the web portal might get disconnected, and difficult to track the status of the submitted job.
* after starting a notebook and closing, job seems to be stuck in limbo
* if script/notebook is not correctly named, can trace back from which job is triggered by which notebook (deltabricks can trace back to original notebook)
*databricks can do co-lab authoring