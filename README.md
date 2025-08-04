###### \# Kubernetes-XOPS Hello App

###### 

###### This project is part of XOPS Micro challenge #5 – Your First Kubernetes Cluster with kind.

###### 

###### It deploys a custom NGINX web server that displays a styled HTML greeting:

###### “Hello Kubernetes-XOPS"



###### Kubernetes Core Components



###### API Server	             It handles all requests (from kubectl, controllers, etc.). Anything you want to do — like create a pod or list nodes — goes through the API Server.

###### Controller Manager	     It watches the cluster and makes things happen to match your desired state. For example: if a pod crashes, the controller starts a new one.

###### Scheduler	             It finds the best node (computer) to run each new pod, based on available resources and rules.

###### etcd	                     It stores all your Kubernetes data — configurations, state, secrets — in a highly consistent key–value store.(**Cluster Database**)

###### kubelet	                     Runs on every node (machine). It takes instructions from the API server and makes sure the containers on its node are healthy and running.(**Node worker**)

###### kube-proxy	             It manages networking rules so your app can be reached using services like ClusterIP and NodePort. It sets up routing so traffic reaches the right pods.(**Network Router**)





###### kubectl get pods -A is used for showing all the pods in all namespaces.

###### kubectl get nodes is used for showing node(s) in the cluster.

###### kubectl get componentstatuses is used for checking the  health of core components in Kubernetes.

###### kubectl describe node is used for showing the details about the node.

###### 

