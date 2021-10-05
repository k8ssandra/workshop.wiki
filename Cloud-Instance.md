# 0c - Cloud Instance Setup
You receive a dedicated training instance in a cloud sponsored by [DataStax](https://datastax.com). Every training instance has a unique address like `wksXXXXXXXX.k8s-workshop.datastaxtraining.com` (ID and workshop name may vary). You can connect to the instance using SSH connection OR using the shell in a browser we have installed for you. In the first case, you will need a CLI terminal like iTerm or Putty, in the second one you need only a browser.

In both cases, you will need a username and password:

```yaml
Username: ec2-user
password: DISPATCHED IN EMAIL
```

## SSH Connection

`ssh ec2-user@<YOURADDRESS> -l ec2-user`

## Web-Based Connection

Just open the <YOURADDRESS> in a browser and open the first link!

![image](https://user-images.githubusercontent.com/1742301/110217723-f89ab180-7eb5-11eb-919f-f7209d8d10cc.png)

## Test

To check if it's all set, execute the command `kubectl get nodes`. If you have an output similar to this, you are good to go.

![image](https://user-images.githubusercontent.com/1742301/109701499-5e73fa00-7b93-11eb-9122-32f270cf3b3e.png)

## Next Step

Ready? Good job, let's move on! Proceed to the [Step I](https://github.com/k8ssandra/workshop/wiki/Setting-Up-K8ssandra)