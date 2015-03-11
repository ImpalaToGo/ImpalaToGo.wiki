ImpalaToGo Quick Start

1. Go to CloudFormation services
2. Press "create stack" button
3. Give name to the stack - for example "ImpalaToGo"
4. select  radio button "specify an Amazon s3 template URL"
And copy-paste this url to there:

https://s3.amazonaws.com/impalatogo/cluster_template/simplel_impala2go_cluster.template


5. Press next.
On the next page: 
ClusterCapacity : Put 1 or more. For the beginning - start with 2-3
ClusterID : Put some name for the cluster, let say “ImpalaToGoCluster”
I2gInstanceType : Select instance type. For the beginning : m3.large is fine
KeyName : select pem key which you have in your disposal. If you do not have any – create one and get back to this wizard.
S3AccessKeyID, S3AccessSecretKey : keys to access your data in s3. Please generate keys without slashes.
S3Bucket: Place where you data is sitting. It should be S3N URL. If you want to try our example data, enter  s3n://impalatogopoc

6. press next
Optionally specify some key to identify your instances. For example put :  
Key: Name
Value: ImpalaToGoPOC
7. press next
8. Press “Create Cluster”

Now you have to wait for the cluster to be ready – it is 


To get cluster information – go to the “output” tab of your stack.
You will find there URL to login, URL for JDBC and MasterDNS

You can login to MasterDNS using ec2-user and key you selected. 
Here you can run impala shell like this:
./shell.sh 

and then you can try this sample usage:

https://github.com/ImpalaToGo/ImpalaToGo/wiki/Sample-usage
