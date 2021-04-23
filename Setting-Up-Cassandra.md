## 1. Setting Up Cassandra

First things first.  [Helm](https://helm.sh/docs/) is kind of like a high-powered package manager for Kubernetes. In order to use the packages for today's workshop, we will need to first add the correct repositories for helm to use.

We will pull recipies from [https://helm.k8ssandra.io/](https://helm.k8ssandra.io/) where you can find all the documentation.

**✅ Step 1: Add the repository to `Helm`** 

```bash
helm repo add k8ssandra https://helm.k8ssandra.io/stable
```

<details> 
  <summary>Click to show output 📃</summary>

```bash
ec2-user@ip-172-31-5-5:~/kubernetes-workshop> helm repo add k8ssandra https://helm.k8ssandra.io/stable
"k8ssandra" has been added to your repositories      
```

</details>
<br>

**✅ Step 2: Update `helm`** 

```bash
helm repo update
```

<details> 
  <summary>Click to show output 📃</summary>

```bash
ec2-user@ip-172-31-5-5:~/kubernetes-workshop> helm repo update
Hang tight while we grab the latest from your chart repositories...                                                                                              
...Successfully got an update from the "k8ssandra" chart repository                                                                                              
Update Complete. ⎈Happy Helming!⎈                    
```
</details>
<br>

**✅ Step 3: Add the repository to `Traefik`(leveraging Ingress)** 

In Kubernetes, network ports and services are most often handled by an Ingress controller. For today's lab, the K8ssandra side of things will be using Traefik.  Let's install that now.

```bash
helm repo add traefik https://helm.traefik.io/traefik
```

<details> 
  <summary>Click to show output 📃</summary>

```bash
ec2-user@ip-172-31-5-5:~/kubernetes-workshop> helm repo add traefik https://helm.traefik.io/traefik
"traefik" has been added to your repositories  
```
</details>
<br>

**✅ Step 4: Update Helm as before**

```bash
helm repo update
```

<details> 
  <summary>Click to show output 📃</summary>

```bash
ec2-user@ip-172-31-5-5:~/kubernetes-workshop> helm repo update
Hang tight while we grab the latest from your chart repositories...                                                                                              
...Successfully got an update from the "k8ssandra" chart repository                                                                                              
...Successfully got an update from the "traefik" chart repository                                                                                                
Update Complete. ⎈Happy Helming!⎈                                                                                                                                
ec2-user@ip-172-31-5-5:
```
</details>
<br>

**✅ Step 5: Install `traefik` with following configuration [traefik.yaml](https://github.com/datastaxdevs/k8ssandra-workshop/blob/main/traefik.yaml)**

```bash
helm install traefik traefik/traefik -f traefik.yaml
```

<details> 
  <summary>Click to show output 📃</summary>

```bash
ec2-user@ip-172-31-5-5:~/kubernetes-workshop> helm install traefik traefik/traefik -f traefik.yaml
NAME: traefik                                                                                                                                                    
LAST DEPLOYED: Tue Nov 17 15:00:53 2020                                                                                                                          
NAMESPACE: default                                                                                                                                               
STATUS: deployed                                                                                                                                                 
REVISION: 1                                                                                                                                                      
TEST SUITE: None    
```
</details>
<br>

Check installation with `watch kubectl get pods`. When the pod is ready and running, open the traefik dashboard using URL `http://<YOURADDRESS>:9000/dashboard/`.

![image](https://user-images.githubusercontent.com/1742301/109794961-b3a51f80-7c16-11eb-900f-52f99c7b0b77.png)

**✅ Step 6: Use Helm to Install K8ssandra**

Let's install our Cassandra by running a helm install of K8ssandra. We will install k8ssandra, using the [configuration file](https://github.com/datastaxdevs/k8ssandra-workshop/blob/main/k8ssandra.yaml). Notice there are three places <YOURADDRESS> to be adjusted with your environment. 

**Edit the file accordingly!** (Replace `<YOURADDRESS>` with the URL you are using). After that, install k8ssandra:

```bash
helm install -f k8ssandra.yaml k8ssandra k8ssandra/k8ssandra
```

<details> 
  <summary>Click to show output 📃</summary>

```bash
ec2-user@ip-172-31-5-5:~/kubernetes-workshop> helm install -f k8ssandra.yaml k8ssandra k8ssandra/k8ssandra
NAME: k8ssandra
LAST DEPLOYED: Tue Mar  2 20:56:12 2021
NAMESPACE: default
STATUS: deployed
REVISION: 1
```
</details>
<br>

Verify everything is up running.  We need to wait till everything has running or completed status before moving on. It may need up to **3 minutes** 

```bash
watch kubectl get pods
```

<details> 
  <summary>Click to show output 📃</summary>

```
Every 2.0s: kubectl get pods
NAME                                                READY   STATUS     RESTARTS   AGE                                                                   
k8ssandra-cass-operator-7d5df6d49-kx7gk             1/1     Running    0          83s
k8ssandra-dc1-default-sts-0                         0/2     Pending    0          65s
k8ssandra-dc1-stargate-644f7fd75b-t6dht             0/1     Init:0/1   0          83s
k8ssandra-grafana-5c6d5b8f5f-dzfv7                  2/2     Running    0          83s
k8ssandra-kube-prometheus-operator-85695ffb-vvhmr   1/1     Running    0          83s
k8ssandra-reaper-operator-79fd5b4655-p8jc9          1/1     Running    0          83s
prometheus-k8ssandra-kube-prometheus-prometheus-0   2/2     Running    1          77s
traefik-746ff9cc4c-tpc56                            1/1     Running    0          72m   
```
</details>
<br>

To exit `watch` use `Ctrl + C`

From this command, we will be able to see the pods as they come online.  Notice the steps as they complete. 

## Verifying Installation

`kubectl get cassandradatacenters`

`kubectl describe CassandraDataCenter dc1`

## Next Step

Proceed to the [Step II](https://github.com/datastaxdevs/k8ssandra-workshop/wiki/Monitoring-Cassandra)