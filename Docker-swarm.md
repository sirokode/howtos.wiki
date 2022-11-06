## Swarm
Swarm enables orchestration on multiple nodes.

You need a docker manager node and worker nodes. 

Any node can be a manager, and a manager node can also be a worker node ( eg single node cluster, manager node  is also worker node).

A cluster can have 3-7 managers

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

### Docker Services
Docker containers on swarm are services

You can also specify how many instances of containers are running at any one time.

```` sh
docker service create --name svc1 --replicas 5 -p 1234:80 nginx 

#To check the service created
docker service ls 

#To check where the replicas are running
docker service ps svc1 

#To see whats running in any node (also manager can run some node tasks, ie as node.)
docker ps 

#remove a service
docker service rm service-name
````
NOTE: try deleting a container in one node and check wether desired state is maintained


### Scale up/down

You can scale up or down depending on your need
```` sh
docker service scale svc1=3  scaling down

docker service scale svc1=7  scaling up
````