spork
=====

### spark setup

```
$ brew install apache-spark
```

installs latest version of spark to:

```
/usr/local/Cellar/apache-spark/1.2.0/
```

where `1.2.0` is the latest release

### AWS setup:

[http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/get-set-up-for-amazon-ec2.html](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/get-set-up-for-amazon-ec2.html)

[http://docs.aws.amazon.com/AWSEC2/latest/CommandLineReference/set-up-ec2-cli-linux.html#setting_up_ec2_command_linux](http://docs.aws.amazon.com/AWSEC2/latest/CommandLineReference/set-up-ec2-cli-linux.html#setting_up_ec2_command_linux)

[http://docs.aws.amazon.com/AutoScaling/latest/DeveloperGuide/GettingStartedTutorial.html](http://docs.aws.amazon.com/AutoScaling/latest/DeveloperGuide/GettingStartedTutorial.html)
```
export AWS_ACCESS_KEY_ID=ABCDE01FGHIJKLMNO2PQ
export AWS_SECRET_ACCESS_KEY=a0bCd+12EFGHi3Jk4lM5nOp6qrS7t8vwxY9ZAB0c
```

https://spark.apache.org/docs/1.1.1/ec2-scripts.html

launch command:

    /usr/local/Cellar/apache-spark/1.2.0/libexec/ec2/spark-ec2 -k dug-key-pair-useast1 -i dug-key-pair-useast1.pem -z us-east-1d -s 1 launch spork-lc
Possibly helpful:

[ampcamp](http://ampcamp.berkeley.edu/3/exercises/launching-a-bdas-cluster-on-ec2.html)

### EMR
[pricing](http://aws.amazon.com/ec2/pricing/)

[AWS tutorial](https://aws.amazon.com/articles/Elastic-MapReduce/4926593393724923)
```
aws emr create-cluster --name SparkCluster --ami-version 3.2 --instance-type m3.xlarge --instance-count 1 --ec2-attributes KeyName=dug-key-pair-uswest1 --applications Name=Hive --bootstrap-actions Path=s3://support.elasticmapreduce/spark/install-spark
```
follow progress with
```
aws emr describe-cluster --cluster-id j-1A2B3C4D56E7
```
(where `j-1A2B3C4D56E7` is the `ClusterId` returned by the `aws emr create-cluster` command)

SSH:
```
ssh hadoop@ec2-01-234-567-890.us-west-1.compute.amazonaws.com -i ~/dug-key-pair-uswest1.pem
```
where `hadoop` is the value of `Cluster.Applications[0].Name` in the JSON returned by `aws emr describe-cluster`, `ec2-01-234-567-890.us-west-1.compute.amazonaws.com` is `Cluster.MasterPublicDnsName`, and `~/dug-key-pair-uswest1.pem` is the path to your key par.

Spark shell, scala:
```
MASTER=yarn-client /home/hadoop/spark/bin/spark-shell
```
Spark shell, python:
```
MASTER=yarn-client /home/hadoop/spark/bin/pyspark
```
[EMR dashboard](https://console.aws.amazon.com/elasticmapreduce/home?region=us-west-1)

Most important of all, termination:
```
aws emr terminate-clusters --cluster-id j-1A2B3C4D56E7
```