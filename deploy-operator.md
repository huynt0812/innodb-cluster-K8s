Architecture:

![architecture](/images/architecture.png)

We can use kubectl to apply raw manifest files to deploy MySQL Operator on Kubernetes

1. First install the Custom Resource Definition (CRD) used by MySQL Operator for Kubernetes
```
kubectl create -f deploy-crds.yml

// Output is similar to:
customresourcedefinition.apiextensions.k8s.io/innodbclusters.mysql.oracle.com created
customresourcedefinition.apiextensions.k8s.io/mysqlbackups.mysql.oracle.com created
customresourcedefinition.apiextensions.k8s.io/clusterkopfpeerings.zalando.org created
customresourcedefinition.apiextensions.k8s.io/kopfpeerings.zalando.org created
```

2. Install the MySQL Operator

```
kubectl apply -f deploy-operator.yml

// Output is similar to:
clusterrole.rbac.authorization.k8s.io/mysql-operator created
clusterrole.rbac.authorization.k8s.io/mysql-sidecar created
clusterrolebinding.rbac.authorization.k8s.io/mysql-operator-rolebinding created
clusterkopfpeering.zalando.org/mysql-operator created
namespace/mysql-operator created
serviceaccount/mysql-operator-sa created
deployment.apps/mysql-operator created
```

3. Verify

```
huynt@huynt-MS-7D48:~/k8s/innodb-cluster$  kubectl get deployment mysql-operator --namespace mysql-operator
NAME             READY   UP-TO-DATE   AVAILABLE   AGE
mysql-operator   1/1     1            1           54m
```

