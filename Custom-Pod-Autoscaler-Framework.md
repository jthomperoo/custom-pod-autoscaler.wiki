# What is it?
The Custom Pod Autoscaler Framework is a way to allow people to create and use custom scalers, similar to the [Horizontal Pod Autoscaler](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/), in Kubernetes.

# Why would I use it?
Kubernetes provides the Horizontal Pod Autoscaler, which allows automatic scaling of the number of replicas in a deployment based on metrics that you feed it. Mostly the metrics used are CPU/memory load, which is sufficient for most applications. You can specify custom metrics to feed into it through the metrics API also.  

The limitation in the Horizontal Pod Autoscaler is that it has a [hard-coded algorithm for assessing these metrics](helperCommandContext):
```
desiredReplicas = ceil[currentReplicas * ( currentMetricValue / desiredMetricValue )]
```
If you need more flexibility in your scaling, beyond this algorithm, Horizontal Pod Autoscaler doesn't meet your needs, you need to write your own scaling logic.  

# What application would need custom scaling?

Taking an example from Google Cloud's tutorial for hosting game servers on Kubernetes, there is a section discussing autoscaling:
> The autoscaler can currently only scale the instance group based on CPU usage, which can be a misleading indicator of DGS load. Many DGSs are designed to consume idle cycles in an effort to optimize the game's simulation.

> As a result, many game developers implement a custom scaling manager process that is DGS aware to deal with the specific requirements of this type of workload. The managed instance group does still serve an important function, however—its default GKE image template includes all the necessary Kubernetes software and automatically registers the node with the master on startup.

The crux of the issue here is that for game servers, it doesn't make sense to scale on CPU load or memory usage, and even if you implemented custom metrics the scaling algorithm wouldn't scale with these in a sensible way. The game servers should scale on number of players on the servers, or number of players looking to join a server - trying to ensure there are always positions available.

# How does it work?
The Custom Pod Autoscaler Framework allows the creation of Custom Pod Autoscalers. Custom Pod Autoscalers run inside the Kubernetes cluster and manage scaling deployments that you specify they manage. Custom Pod Autoscalers contain custom logic which is triggered on a set interval. The custom logic handles gathering metrics then evaluating them for the deployment being managed. This custom logic can be written in any language or framework, it just needs to be started by a shell command.

# Developing Custom Pod Autoscalers
Custom Pod Autoscalers are docker images made up of two parts, Custom Pod Autoscaler Base and Custom User Logic.

## Custom Pod Autoscaler Base
The Custom Pod Autoscaler Base is a program that is embedded into the Docker image; its core functions are handling interactions with Kubernetes and triggering scaling checks.  
The Custom Pod Autoscaler Base is found and built in the [jthomperoo/custom-pod-autoscaler](https://github.com/jthomperoo/custom-pod-autoscaler) repo. It is distributed as either a binary for you to embed in your own Docker images, or as an already built Docker image for you to extend.

## Custom User Logic
The Custom User Logic is where the custom scaling exists in the Custom Pod Autoscaler. 

