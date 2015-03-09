Welcome to the ImpalaToGo wiki!
ImpalaToGo is query engine capable to give you efficient SQL processing, despite separating storage tier and computing cluster.
ImpalaToGo is based on Cloudera Impala sources with several changes.
* It is disconnected from Hadoop HDFS. You can run it on machines without HDFS running. 
* It reads data from S3 or remote HDFS and use local disks to cache it. Actually - any DFS will do.

In the rest things it is Impala as is with its pros and cons.

So when it is useful?

First - if you have data on s3 - ImpalaToGo can work with it, and will do its best to cache data on local drives. So now You free from writing own scripts to keep hot part of data to local HDFS.

Second - if you have Your data on HDFS but for some reason do not want to run Impala on the same cluster. Possible reasons are :
* Your hadoop cluster has version of CDH or other distribution which does not include impala.
* There is not enough free RAM on Your hadoop cluster. 




