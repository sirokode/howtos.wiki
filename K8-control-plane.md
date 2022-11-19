## Controller

Decide on a node to be the K8 controller or control plane

Create by
```` sh
sudo kubeadm init --ignore-preflight-errors=all
````

Make note of the info required by nodes to join the network
```` sh
mkdir -p $HOME/.kube
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config

Alternatively, if you are the root user, you can run:

  export KUBECONFIG=/etc/kubernetes/admin.conf

You should now deploy a pod network to the cluster.
Run "kubectl apply -f [podnetwork].yaml" with one of the options listed at:
  https://kubernetes.io/docs/concepts/cluster-administration/addons/

````

### Network

Create weave network on the control plane
```` sh
kubectl apply -f https://github.com/weaveworks/weave/releases/download/v2.8.1/weave-daemonset-k8s.yaml
````

Should see something like
```` sh
serviceaccount/weave-net created
clusterrole.rbac.authorization.k8s.io/weave-net created
clusterrolebinding.rbac.authorization.k8s.io/weave-net created
role.rbac.authorization.k8s.io/weave-net created
rolebinding.rbac.authorization.k8s.io/weave-net created
daemonset.apps/weave-net created
````
Can only be one network per cluster

### On nodes, join network
Use above joining info (has keys) for joining the network/cluster

Test that nodes joined
```` sh
kubectl get nodes
````


