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

Taking an example from [Google Cloud's tutorial for hosting game servers on Kubernetes](https://cloud.google.com/solutions/gaming/running-dedicated-game-servers-in-kubernetes-engine), there is a section discussing autoscaling:
> The autoscaler can currently only scale the instance group based on CPU usage, which can be a misleading indicator of DGS load. Many DGSs are designed to consume idle cycles in an effort to optimize the game's simulation.

> As a result, many game developers implement a custom scaling manager process that is DGS aware to deal with the specific requirements of this type of workload.

The crux of the issue here is that for game servers, it doesn't make sense to scale on CPU load or memory usage, and even if you implemented custom metrics the scaling algorithm wouldn't scale with these in a sensible way. The game servers should scale on number of players on the servers, or number of players looking to join a server - trying to ensure there are always positions available.

# How does it work?
The Custom Pod Autoscaler Framework allows the creation of Custom Pod Autoscalers. Custom Pod Autoscalers run inside the Kubernetes cluster and manage scaling deployments.  

A Custom Pod Autoscaler has a base program that interacts with user-defined scaling logic through shell commands, piping relevant information into them. When developing a Custom Pod Autoscaler you define logic for two stages:

* Metric gathering - collecting or generating metrics; can be calling metrics APIs, running calculations locally, making HTTP requests.
* Evaluating metrics - taking these gathered metrics and using them to decide how many replicas a resource should have.

These two pieces of logic are all the custom logic required to build a Custom Pod Autoscaler, the base program will handle all Kubernetes API interactions for scaling/retrieving resources. This logic just needs to communicate back to the base program by writing the output of its results to standard out.  

See the [examples for more information](https://github.com/jthomperoo/custom-pod-autoscaler/tree/master/example).

# Deploying Custom Pod Autoscalers
The easiest way to deploy a Custom Pod Autoscaler is by using the [Custom Pod Autoscaler Operator](https://github.com/jthomperoo/custom-pod-autoscaler-operator), which handles provisioning all required Kubernetes resources in order to run the Custom Pod Autoscaler.  

See the [install guide for installing the Custom Pod Autoscaler Operator](https://github.com/jthomperoo/custom-pod-autoscaler-operator/blob/master/INSTALL.md).  

Once the Custom Pod Autoscaler Operator is installed, it is easy to deploy and manage Custom Pod Autoscalers. To deploy a Custom Pod Autoscaler, simply use a Kubernetes YAML configuration and apply it to the cluster.  
`cpa.yaml`
```yaml
apiVersion: custompodautoscaler.com/v1alpha1
kind: CustomPodAutoscaler
metadata:
  name: example-cpa
spec:
  image: example-cpa:latest
  selector: app=example-managed-app
  config: 
    - name: interval
      value: "5000"
```
This describes a Custom Pod Autoscaler, managing `example-managed-app`, running the Custom Pod Autoscaler image `example-cpa:latest`. Configuration has been added, with `interval` set to `5000`, meaning that the scaling check will happen every 5 seconds. This Custom Pod Autoscaler can be applied to the cluster by simply applying it with `kubectl`.
```bash
kubectl apply -f cpa.yaml
```
This will create the Custom Pod Autoscaler described above, alongside any required Kubernetes resources. You can manage the Custom Pod Autoscaler like any Kubernetes resource, e.g.
```bash
# Get all Custom Pod Autoscalers on the cluster
kubectl get custompodautoscalers
# Delete a Custom Pod Autoscaler
kubectl delete custompodautoscaler example-cpa
```

# Developing Custom Pod Autoscalers
Custom Pod Autoscalers are docker images made up of two parts, Custom Pod Autoscaler Base and Custom User Logic.

## Custom Pod Autoscaler Base
The Custom Pod Autoscaler Base is a program that is embedded into the Docker image; its core functions are handling interactions with Kubernetes and triggering scaling checks. The Custom Pod Autoscaler Base has a number of hooks, points at which it will call out to Custom User Logic to gather metrics or evaluate gathered metrics.  
The core loop which the Custom Pod Autoscaler Base operates on is this:
1. Get the info of the resource being managed.
1. Call custom logic for gathering metrics, pipe in resource info.
2. Collect output of metric gathering.
4. Feed the gathered metrics to custom logic for evaluating metrics, pipe in metrics and resource info.
5. Collect output of evaluation.
6. Use this evaluation to specify how many replicas a deployment should have.

The Custom Pod Autoscaler Base is developed and built in the [jthomperoo/custom-pod-autoscaler](https://github.com/jthomperoo/custom-pod-autoscaler) repo. It is distributed as either a binary for you to embed in your own Docker images, or as an already built Docker image for you to extend.

## Custom User Logic
The Custom User Logic is where the custom scaling exists in the Custom Pod Autoscaler. This custom logic can be in any language or framework, the only requirement is it needs to be started by a shell command. The Custom Pod Autoscaler base will trigger the custom logic through a shell command, piping in relevant information. If the custom logic exits with exit code `0` it is assumed to have worked, otherwise it is assumed an error has occurred and the error will be caught by the Custom Pod Autoscaler Base and `stderr` output will be captured. There are two types of custom logic that can be written, metric logic and evaluation logic.

### Metric logic

Metric logic is responsible for gathering metrics. This logic is run either in `per-pod` mode or `per-resource` mode.

* `per-pod` - runs for each pod in the resource, with the pod information piped into it in JSON.
* `per-resource` - runs only once for the resource, with the resource info piped into it in JSON.

The metric logic then outputs any metrics it gathers/generates into `stdout`, which is collected and read by the Custom Pod Autoscaler Base. 

### Evaluation logic
Evaluation logic is responsible for making decisions on how to scale based on previously gathered metrics. This logic is run once per deployment, after all metrics have been gathered. The gathered metrics are piped into the evaluation logic in JSON. The evaluation logic then outputs its decision on how many replicas to scale to into `stdout`, which is collected and read by the Custom Pod Autoscaler Base.  

For complete examples of a Custom Pod Autoscaler, see the [Custom Pod Autoscaler examples](https://github.com/jthomperoo/custom-pod-autoscaler/tree/master/example)