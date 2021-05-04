# 7. Backup

K8ssandra includes Medusa for Apache Cassandra™ to handle backup and restore for your Cassandra nodes. Recently Medusa was upgraded to introduce support for all S3 compatible backends, including MinIO, the popular k8s-native object storage suite. Let’s see how to set up K8ssandra and MinIO to backup Cassandra in just a few steps.

## Deploy MinIO

Similar to K8ssandra, MinIO can be simply deployed through Helm.

`helm repo add minio https://helm.min.io/`

The MinIO Helm charts allow you to do several things at once at install time:

* Set the credentials to access MinIO
* Create a bucket for your backups that can be set as default

You can create a k8ssandra-medusa bucket and use minio_key/minio_secret as the credentials, and deploy MinIO in a new namespace called minio by running the following command:

`helm install --set accessKey=minio_key,secretKey=minio_secret,defaultBucket.enabled=true,defaultBucket.name=k8ssandra-medusa minio minio/minio -n minio --create-namespace`

After the `helm install` command has completed, you should see something similar to this in the minio namespace:

```
$ kubectl get all -n minio

NAME                        READY   STATUS    RESTARTS   AGE
pod/minio-5fd4dd687-gzr8j   1/1     Running   0          109s

NAME            TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)    AGE
service/minio   ClusterIP   10.96.144.61   <none>        9000/TCP   109s

NAME                    READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/minio   1/1     1            1           109s

NAME                              DESIRED   CURRENT   READY   AGE
replicaset.apps/minio-5fd4dd687   1         1         1       109s
```

## Deploy Medusa

Now that MinIO is up and running, you can install Medusa and create a secret to access the bucket. Create a `medusa_secret.yaml` file with the following content:

```
apiVersion: v1
kind: Secret
metadata:
 name: medusa-bucket-key
type: Opaque
stringData:
 # Note that this currently has to be set to medusa_s3_credentials!
 medusa_s3_credentials: |-
   [default]
   aws_access_key_id = minio_key
   aws_secret_access_key = minio_secret
```

Now apply the file: `kubectl apply -f medusa_secret.yaml`

You should now see the medusa-bucket-key secret:

```
$ kubectl get secrets -n k8ssandra

NAME                  TYPE                                  DATA   AGE
default-token-twk5w   kubernetes.io/service-account-token   3      4m49s
medusa-bucket-key     Opaque                                1      45s
```

You can then deploy Medusa. Add this part to the `k8ssamdra.yaml` file and upgrade the deployment:

```
medusa:
  enabled: true
  storage: s3_compatible
  storage_properties:
      host: minio.minio.svc.cluster.local
      port: 9000
      secure: "False"
  bucketName: k8ssandra-medusa
  storageSecret: medusa-bucket-key
```

`helm upgrade k8ssandra k8ssandra/k8ssandra -f k8ssandra.yaml`

## Next Step

Proceed to the [Step VIII](https://github.com/k8ssandra/workshop/wiki/Running-Repairs)