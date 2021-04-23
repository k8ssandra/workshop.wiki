## 6. Running Repairs

Repairs are a critical anti-entropy operation in Cassandra. In the past, there have been many custom solutions to manage them outside of your main Cassandra Installation. In K8ssandra, there is a tool called [Reaper](http://cassandra-reaper.io/) (contributed by Spotify and developed by TLP) that eliminates the need for a custom solution. Just like K8ssandra makes Cassandra setup easy, Reaper makes configuration of repairs even easier.

**✅ Step 1: Check the cluster’s health**

Navigate to your cloud instance link list and click on reaper or use the `http://repair.<YOURADDRESS>:8080/webui/` link

![images](https://github.com/datastaxdevs/k8ssandra-workshop/blob/main/Images/home-repear.png)

If you are running this locally then navigate to `repair.localhost:8080/webui/`

Notice the way that the nodes are displayed inside the datacenter for the cluster.

![OK](https://github.com/datastaxdevs/k8ssandra-workshop/blob/main/Images/reaper1.png?raw=true)

The color of the nodes indicates the overall load the nodes are experiencing at the current moment. 

**✅ Step 2:  Schedule a cluster repair**

On the left hand side, notice the schedule menu option.

![OK](https://github.com/datastaxdevs/k8ssandra-workshop/blob/main/Images/reaper2.png?raw=true)

Click _Schedule_

![OK](https://github.com/datastaxdevs/k8ssandra-workshop/blob/main/Images/reaper3.png?raw=true)

Click _add schedule_ and fill out the details when you are done click the final _add schedule_ to apply the new repair job.  A Cassandra best practice is to have one repair complete per week to prevent zombie data from coming back after deletion. 

![OK](https://github.com/datastaxdevs/k8ssandra-workshop/blob/main/Images/reaper4.png?raw=true)

Notice the new repair added to the list.

**✅ Step 3:Run a cluster repair**

On the repair job you just configured, click the _Run now_ button.  

![OK](https://github.com/datastaxdevs/k8ssandra-workshop/blob/main/Images/reaper5.png?raw=true)

Notice the repair job kicking off.

For more reading on Reaper, visit [this link](https://medium.com/rahasak/orchestrate-repairs-with-cassandra-reaper-26094bdb59f6)

## YOU ARE DONE!

Amazing work! Now go to the github repo and [submit your assignment](https://github.com/datastaxdevs/k8ssandra-workshop/issues/new?assignees=HadesArchitect&labels=homework&template=homework-assignment.md&title=%5BHW%5D+%3CNAME%3E)! You did a good job so let us proof it with your "K8ssandra Workshop" achievement unlocked!