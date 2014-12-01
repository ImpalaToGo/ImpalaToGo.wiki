In this page we describe design of ImpalaToGo. We will not describe whole Impala, but only describe parts relevant to changes we did.


The goal of change was - to make Impala to be independent from Hadoop in minimal efforts. 
Main Impala's hadoop dependency is HDFS. 
So we had a hard question - what should be HDFS replacement? We do not see any other DFS to be significantly better then HDFS. Each one has own pros and cons. 

Easy option to connect impala to remote storage will strip impala from its serious advantage - data locality. 

We decided that introduction of caching layer will do. In one hand it enable us to work with any DFS, in other - give data locality. Introduction of caching layer also give big advantage when working with S3 or other cloud storage.

In a nutshell design of our caching layer is to use local disks for the caching and use consistent hash algorithm for data placement. 

In general any db engine works in following stages: SQL is parsed, translated into execution plan, and than this plan is executed.

Now lets be more Impala specific.

SQL is parsed translated it into query plan.  
In the lower layer of plan tree there are scan nodes. These scan nodes work with specific ranges in the data. To create correct planner nodes planner has to know list of files and their respective blocks. This information is read from HDFS. Here we simply change HDFS back to generic DFS interface. Or to be precise - just remove check that DFS is indeed HDFS as Impala used to do.

Now plan should be divided into plan fragments. Plan fragment is part of execution plan to be run on specific cluster node. In this stage planner asks HDFS about blocks physical locations. It is doing so to ensure data locality.  Here we do the trick. We do not turn to DFS,but use consistent hashing to tell "where we want this data to be cached". As a result for the same file the same node is selected. 

Now all plan fragments are generated and sent to nodes. Here is a place to another our change. Instead of going to HDFS, as it used to be we do the following:
1. Check if data already in our cache. If so - we open local file
2. If data is not here - we run async process of downloading it from remote DFS to local drive.


How cache is organized? It is simply directory structure resembling remote DFS, starting by default in /var/cache/impalatogo

