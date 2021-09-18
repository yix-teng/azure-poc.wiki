# findings
* when creating external spark tables with partitions, RECOVER PARTITIONS commands are required to recover the parititons. Else those tables will also return 0 records.
* only have 2 executors and max 3 with the small size (4vcpu)...to check with prasanna