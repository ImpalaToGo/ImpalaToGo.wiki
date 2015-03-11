Welcome to the ImpalaToGo wiki! ImpalaToGo is a query engine capable of giving you efficient SQL processing, despite a separate storage tier and computing cluster. ImpalaToGo is based on Cloudera Impala sources, but with several changes:
* It is disconnected from Hadoop HDFS. You can run it on machines without having to run HDFS. 
* It reads data from S3 or remote HDFS and uses local disks to cache it. Actually, - any DFS will do.

The rest of its functions share the same pros and cons as Impala.

So, when is it useful?

If you have data on S3 - ImpalaToGo can work with it,- and will do its best to cache data on local drives. So now you no longer need to write your own scripts in order to keep hot parts of your data in your local HDFS.

If you have data on HDFS, but for some reason do not want to run Impala on the same cluster. Possible reasons for this are:
* Your Hadoop cluster has a version of CDH or another distribution that does not include Impala.
* There is not enough free RAM on your Hadoop cluster.




