## Architecture

![backup](/images/backup.png)

### Use backup.yml manifest

```yaml
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: devcluster-sa
  namespace: default
---
apiVersion: v1
kind: Secret
metadata:
  name: devcluster-cluster-secret
  namespace: default
stringData:
  rootUser: "root"
  rootHost: "%"
  rootPassword: "root"
---
apiVersion: mysql.oracle.com/v2
kind: InnoDBCluster
metadata:
  name: devcluster
spec:
  instances: 3
  router:
    instances: 1
  secretName: devcluster-cluster-secret
  tlsUseSelfSigned: true
  
  backupProfiles:
    - name: backupprofile  
      dumpInstance:         
        dumpOptions:
        storage:
          persistentVolumeClaim:
            claimName: backup-pvc
  backupSchedules:
    - name: fiveminbackup
      schedule: "*/5 * * * *" 
      backupProfileName: backupprofile 
      enabled: true 
```

 I have configured it to take backups every five minutes.

 `spec.backupProfiles` - Defines how the backup should be taken. Here, we specify the PVC to store the backups and dump options to include or exclude specific databases.

 `spec.backupSchedules` - Defines when the backup should be taken. Here, we specify the cronjob to periodically take the backup.

 Deploy:

 ```
 kubeclt apply -f backup.yml
 ```

 ![backup2](/images/backup2.png)

 Once the configurations are applied, we can list the backup custom resources created by the operator.

```
 huynt@huynt-MS-7D48:~/k8s/innodb-cluster$ kubectl get mysqlbackups
NAME                                   CLUSTER      STATUS      OUTPUT                                 AGE
devcluster-fiveminbackup251009162003   devcluster   Completed   devcluster-fiveminbackup251009162003   7m30s
devcluster-fiveminbackup251009162504   devcluster   Completed   devcluster-fiveminbackup251009162504   2m29s
```
