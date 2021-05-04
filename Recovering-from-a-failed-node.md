With K8ssandra, recovering from a failed node is very easy, because it takes care of the operations. As it fully automated, this exercise is going to be the shortest one, simple as 1, 2, 3:

1. Get the list of the pods:

`kubectl get pods`

2. Terminate a Cassandra pod abruptly (for example, the one numbered `0` in the stateful set):

`kubectl delete pod k8ssandra-dc1-default-sts-0 --grace-period 5`

5 seconds is not enough for Cassandra to terminate gracefully so it will lead to an emergency stop.

3. Watch the k8ssandra taking care of the emergency: 

`watch kubectl get pods`

You will see how it schedules a new pod

*Hint* To see the whole process including termination, you can execute this process like this:

```
kubectl delete pod k8ssandra-dc1-default-sts-0 --grace-period 10 &
watch kubectl get pods
```

## Next Step

Proceed to the [Step IV](https://github.com/k8ssandra/workshop/wiki/Scaling-Up-and-Down)