* when using pipelines for partioned files, polybase is not possible due to lack of partition discovery
* saving as template to clone pipelines is the most efficient than cloning as it'll auto create the neseaary data sources
* PolyBase can't load rows that have more than 1,000,000 bytes of data (1MB).