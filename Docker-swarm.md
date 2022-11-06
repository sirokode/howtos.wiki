## Swarm
Swarm enables orchestration on multiple nodes.

You need a docker manager node and worker nodes. Any node can be a manager, but only one manager at a time.

(But, a cluster can have 3-7 managers)

Check if node is controller and has swarm running
```` sh
docker info
````

### Swarm Init
On the node to be controller, init swarm
```` sh
docker swarm init
````

### Join swarm
Copy the init info provided and run on the nodes that need to join swarm

Alternative, you can also join by using 
```` sh
#docker swarm join --token the-token-either-manager-or-worker-token
````
