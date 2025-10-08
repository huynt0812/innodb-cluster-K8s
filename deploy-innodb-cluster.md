To create a MySQL InnoDB Cluster, first you need to create a secret with credentials for your intended MySQL root user to use in performing administrative tasks in the cluster.

```
kubectl create secret generic mypwds \
        --from-literal=rootUser=root \
        --from-literal=rootHost=% \
        --from-literal=rootPassword="sakila"
```

The above generic K8s secret creates a root user root and password test for demo purposes.

![secret](/images/mypwds.png)

Now define your MySQL InnoDB Cluster, with a reference to the mypwds secret. For this demo, you can create a file `mycluster.yaml`

The above configuration creates an InnoDB Cluster with three MySQL Server instances and one MySQL Router instance. Apply the configuration with the following command:

```
kubeclt apply -f mycluster.yaml
```

These pods will be running

![pods](/images/pods.png)

You can watch the cluster creation process with the kubectl --watch flag

```
huynt@huynt-MS-7D48:~/k8s/innodb-cluster$ kubectl get innodbcluster --watch
NAME        STATUS   ONLINE   INSTANCES   ROUTERS   TYPE   AGE
mycluster   ONLINE   1        3           1                2m17s
mycluster   ONLINE   2        3           1                2m17s
mycluster   ONLINE   2        3           1                2m22s
mycluster   ONLINE   3        3           1                2m29s 
```

After the cluster is created, you can connect to it with the InnoDB Cluster Service by using the MySQL shell or port forwarding. To use port fowarding, run the following command:


```
huynt@huynt-MS-7D48:~/k8s/innodb-cluster$ kubectl port-forward service/mycluster mysql
Forwarding from 127.0.0.1:3306 -> 6446
Forwarding from [::1]:3306 -> 6446
Handling connection for 3306
```

On another terminal, you can connect to the cluster

```
huynt@huynt-MS-7D48:~$ mysql -h127.0.0.1 -P3306 -uroot -p
Enter password: 
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 7741
Server version: 8.0.32 MySQL Community Server - GPL

Copyright (c) 2000, 2025, Oracle and/or its affiliates.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> show databases;
+-------------------------------+
| Database                      |
+-------------------------------+
| information_schema            |
| mysql                         |
| mysql_innodb_cluster_metadata |
| performance_schema            |
| sys                           |
| test                          |
+-------------------------------+
6 rows in set (0,05 sec)

mysql> 
```

Another way to connect to the cluster:

```
huynt@huynt-MS-7D48:~/k8s/innodb-cluster$ kubectl run --rm -it myshell2 --image=mysql/mysql-operator:8.0.32-2.0.8 -- mysqlsh
If you don't see a command prompt, try pressing enter.

 MySQL  JS > \connect root@mycluster
Creating a session to 'root@mycluster'
Please provide the password for 'root@mycluster': ******
Save password for 'root@mycluster'? [Y]es/[N]o/Ne[v]er (default No): y
Fetching schema names for auto-completion... Press ^C to stop.
Your MySQL connection id is 503 (X protocol)
Server version: 8.0.32 MySQL Community Server - GPL
No default schema selected; type \use <schema> to set one.
 MySQL  mycluster:33060+ ssl  JS > c = class
class
 MySQL  mycluster:33060+ ssl  JS > c = db
db   dba
 MySQL  mycluster:33060+ ssl  JS > c = dba.get
getCluster()     getClusterSet()  getReplicaSet()
 MySQL  mycluster:33060+ ssl  JS > c = dba.getCluster()
<Cluster:mycluster>
 MySQL  mycluster:33060+ ssl  JS > c.listRouters()
{
    "clusterName": "mycluster", 
    "routers": {
        "mycluster-router-75cdfd44f8-w79d7::": {
            "hostname": "mycluster-router-75cdfd44f8-w79d7", 
            "lastCheckIn": "2025-10-08 16:21:11", 
            "roPort": "6447", 
            "roXPort": "6449", 
            "rwPort": "6446", 
            "rwXPort": "6448", 
            "version": "8.0.32"
        }
    }
}
 MySQL  mycluster:33060+ ssl  JS > c.status()
{
    "clusterName": "mycluster", 
    "defaultReplicaSet": {
        "name": "default", 
        "primary": "mycluster-0.mycluster-instances.default.svc.cluster.local:3306", 
        "ssl": "REQUIRED", 
        "status": "OK", 
        "statusText": "Cluster is ONLINE and can tolerate up to ONE failure.", 
        "topology": {
            "mycluster-0.mycluster-instances.default.svc.cluster.local:3306": {
                "address": "mycluster-0.mycluster-instances.default.svc.cluster.local:3306", 
                "memberRole": "PRIMARY", 
                "mode": "R/W", 
                "readReplicas": {}, 
                "replicationLag": "applier_queue_applied", 
                "role": "HA", 
                "status": "ONLINE", 
                "version": "8.0.32"
            }, 
            "mycluster-1.mycluster-instances.default.svc.cluster.local:3306": {
                "address": "mycluster-1.mycluster-instances.default.svc.cluster.local:3306", 
                "memberRole": "SECONDARY", 
                "mode": "R/O", 
                "readReplicas": {}, 
                "replicationLag": "applier_queue_applied", 
                "role": "HA", 
                "status": "ONLINE", 
                "version": "8.0.32"
            }, 
            "mycluster-2.mycluster-instances.default.svc.cluster.local:3306": {
                "address": "mycluster-2.mycluster-instances.default.svc.cluster.local:3306", 
                "memberRole": "SECONDARY", 
                "mode": "R/O", 
                "readReplicas": {}, 
                "replicationLag": "applier_queue_applied", 
                "role": "HA", 
                "status": "ONLINE", 
                "version": "8.0.32"
            }
        }, 
        "topologyMode": "Single-Primary"
    }, 
    "groupInformationSourceMember": "mycluster-0.mycluster-instances.default.svc.cluster.local:3306"
}
 MySQL  mycluster:33060+ ssl  JS > 
Bye!
```

