## 2. Monitoring Cassandra

**✅ Step 1: Monitor your system**

K8ssandra takes monitoring and observability very seriously and provides us with built-in Grafana and Prometheus (but of course you can use external - batteries are included but swappable).

To find the UI for Grafana and Prometheus use the links page in your instance and click on the corresponding Grafana and Prometheus. If running on a local kind cluster navigate to `<YOURADDRESS>:8080/prometheus/` and `<YOURADDRESS>:8080/grafana/` 

*For Grafana the credentials are:*
```yaml
username: admin
password: secret
```

(Note: If you wanted to retrieve the values using `kubectl`, you could have used the commands below)

```
helm show values k8ssandra/k8ssandra | grep "adminUser"
helm show values k8ssandra/k8ssandra | grep "adminPassword"
```

![images](https://raw.githubusercontent.com/k8ssandra/workshop/main/Images/home-grafana.png?raw=true)

Locate the panel on the left and pick `Dashboard > Manage`. Then click the ellipsis to show the available dashboards
![images](https://raw.githubusercontent.com/k8ssandra/workshop/main/Images/grafana-1.png)

Cassandra Overview
![images](https://raw.githubusercontent.com/k8ssandra/workshop/main/Images/grafana-2.png)

Cassandra Cluster Condenses
![images](https://raw.githubusercontent.com/k8ssandra/workshop/main/Images/grafana-3.png)

Cassandra Node Metrics
![images](https://raw.githubusercontent.com/k8ssandra/workshop/main/Images/grafana-4.png)

## Next Step

Proceed to the [Step III](https://github.com/k8ssandra/workshop/wiki/Recovering-from-a-failed-node)