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