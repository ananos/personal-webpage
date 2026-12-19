---
title: Orchestrators come and go, the abstractions stay
date: 2026-12-19
profile: false
summary: >-
  Will Kubernetes still be mainstream in five years? I went back to see
  what we had to change in an application when we changed the software
  that ran it.
tags:
  - Kubernetes
  - Orchestration
  - Networking
  - Sandboxing
---

A few days ago, a group of friends got into a long discussion about whether
Kubernetes will still be mainstream in five years.

We all agreed that we need a way to package an application, describe how
to deploy it and make sure it keeps running. Some of us argued that, since
we’ll still need all of the above in five years, we’ll still be using
Kubernetes.

The others had a fairly good argument. We still need virtualization.
How many of us use the same virtualization software we used 15 years ago?

I was one of the people arguing that Kubernetes would stay. At some
point I even claimed that Kubernetes introduced the deployment
definition. It didn’t.

So I went back and had a look at the tools we mentioned. I come from the
systems and research side and I haven’t operated most of them in production.
I was particularly interested in what we had to change in an application
each time we changed the software underneath it.

What I found is that we kept the abstractions and swapped the software
that implements them.

Say we run a build service. I’d like to answer four questions.

1. Who makes sure our workers keep running?
2. Who picks the machine they run on?
3. Who decides what they can talk to?
4. Which kernel runs their code?

{{< diagram src="fig-timeline.svg" alt="Opsware in 2002, VMware vMotion in 2003, Mesos in 2009, Azure Cloud Services in 2010, CloudFormation in 2011, Docker in 2013, Kubernetes in 2014 and Agent Substrate in 2026." caption="Azure let us specify the instance count in 2010, four years before Kubernetes." >}}

## Who makes sure our workers keep running?

We have a queue of build requests and ten workers. Each worker picks
up a request, builds the application and uploads the binaries.

In January 2010, [an article in MSDN Magazine][azure2010] showed how to
change the number of instances of a role in Windows Azure. Here’s the
relevant part of the service configuration file for ten instances.

```xml
<Instances count="10" />
```

We would define a worker role, build the [service package][azurepackage]
and upload it along with the configuration file. If a physical server
failed, the [Azure Fabric Controller][azurefabric] would take care of
bringing the affected VMs up on another machine.

On Mesos, [Marathon][marathonapp] had an `instances` field in its
application definition. In a Kubernetes Deployment, we’d write
something along these lines.

```yaml
spec:
  replicas: 10
```

{{< diagram src="fig-instance-count.svg" alt="Azure Cloud Services, Marathon on Mesos and a Kubernetes Deployment each take a number of instances." caption="We set `count` in Azure, `instances` in Marathon and `replicas` in Kubernetes." >}}

So, was this what I meant by a “deployment definition”?

To keep ten copies of our worker running we could have used a
[ReplicationController][rc]. Kubernetes had one [before 1.0][k016].
Today, if we delete one of the ten pods in our Deployment, the
[ReplicaSet controller][rs] creates another one.

Now let’s change the container image of the worker. We’d like to have
ten workers available throughout the upgrade and we can afford to run
two extra ones. How do we describe this?

```yaml
spec:
  replicas: 10
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 2
```

This is where the [Deployment][deployment] comes in. The Deployment
controller creates a new ReplicaSet. Assuming all ten workers are healthy,
it can start two new ones. If neither becomes ready, it won’t scale down
the old ReplicaSet.

{{< diagram src="fig-rollout.svg" alt="In this rollout we start two new pods alongside the ten old ones. Once both are ready we remove two old pods and start two more. We finish with ten new pods." caption="With two new pods ready, we can scale the old ReplicaSet down to eight." >}}

Changing the number of replicas from ten to twenty doesn’t trigger a
rollout. Changing the image in the pod template does.

The Deployment itself was [alpha in 1.1 and beta in 1.2][k12]. It became
[stable in 1.9][k19], in December 2017.

### What we asked these systems to do

Here’s what we asked some of these systems to do, and what we had to
specify.

| Task | Examples | What we specified |
| --- | --- | --- |
| Keep a set of machines configured the same way | [CFEngine][cfengine], [Opsware][opsware] | The configuration policy |
| Provision a VM without asking someone to pick a server | [Eucalyptus][eucalyptus], [OpenStack Nova][nova] | An image, a machine type and a network |
| Create a network, a VM and a volume in the right order | [CloudFormation][cfn], [OpenStack Heat][heat] | The resources and their dependencies |
| Package the application with its dependencies | [Docker][docker] | A container image |
| Keep a service up across several machines | [Marathon][marathon] on Mesos, [Docker swarm mode][swarm] | The application and the number of instances |
| Run a mix of containers, Java applications and VMs | [Nomad][drivers] | A task and the driver that runs it |

What if we change a resource without going through CloudFormation?
We can ask CloudFormation to [detect the change][drift]. For supported
resources, we can also apply a [drift-aware change set][changeset] to
bring the resource back in sync with the template.

When we deleted a pod earlier, did we have to reapply the manifest?
The ReplicaSet controller keeps comparing the number of pods we asked
for with the number it finds and acts on the difference. This is called
reconciliation. It also predates Kubernetes, as the authors of
[Borg, Omega, and Kubernetes][borg] explain.

What I particularly like about Kubernetes is that we can add
[our own resource and controller][crd] and use the same mechanism.
For instance, with [KubeVirt][kubevirt] installed, we can ask Kubernetes
to run a VM. We can even ask it to [move the running VM to a different
node][migration]. We could do this with [VMware vMotion][vmotion] back
in 2003.

### Scaling the workers with the queue

Back to our builds. Why keep ten workers around when the queue is empty?

We can use [KEDA][keda] to scale the Deployment down to zero. In the
[2024 CNCF survey][cncf24], 16% of the respondents to the question on
graduated projects used KEDA in production. In [2025][cncf25projects],
22% did.

When the first request comes in, KEDA sets the replica count of our
Deployment to one. From then on, the Horizontal Pod Autoscaler (HPA)
adjusts it based on the length of the queue. The Deployment controller
updates the ReplicaSet and the ReplicaSet controller creates the pods.

What if none of our machines has enough memory for the new pod? The
scheduler marks it as unschedulable. A [node autoscaler][nodes] can
then add a machine.

{{< diagram src="fig-scaling-loops.svg" alt="KEDA and the HPA both adjust the Deployment’s replica count. The ReplicaSet controller creates pods. If the scheduler can’t place a pod, a node autoscaler can add a machine." caption="KEDA sets the replica count to one. The HPA adjusts it as the queue grows or shrinks." >}}

How long does it take from the time we submit a request to the time we
start compiling? With the [default settings][polling], KEDA polls every
30 seconds at zero replicas. We don’t have to wait for the HPA’s next
15-second cycle to start the first worker. We may, however, have to wait
for a VM to boot and for the node to pull the image.

I find scaling down a lot more interesting. We have ten workers, eight of
which are busy. We ask for eight replicas. Which two pods will go away?

One of the workers may have just started linking the kernel we’ve spent
an hour compiling. How would the ReplicaSet controller know? We can
[give it a hint][deletion] as to which pods we’d prefer to delete.
There’s no guarantee it’ll pick the two idle ones.

For long builds I’d probably use [a Job per build][jobs]. Each worker
would pick up a single build and exit when it finished. We’d save
ourselves the trouble of trying to guess which workers are idle.

As for the machines, Cluster Autoscaler adds nodes to one of the
groups we’ve configured. [Karpenter][karpenter] can pick the type of
machine to launch based on the pending pods and the constraints we’ve
set in the NodePool. We can use the same Deployment with either one.

Among [Datadog’s customers][datadog], Karpenter provisioned about 11% of
the Kubernetes nodes in October 2023 and 34% in October 2025. Over the
same period, Cluster Autoscaler’s share went from about 40% to 25%.

## Who picks the machine?

[Mesos][mesos] had a pretty straightforward way of sharing a cluster.
It would offer a framework, say Marathon, a number of CPUs and some memory
on a particular machine. Marathon could accept the offer and decide which
of its tasks to run there, or decline it. Another framework could use the
same cluster to schedule batch jobs.

In July 2024, [Uber finished migrating its shared stateless services][uber]
from Mesos to Kubernetes. To get an idea of the scale, Uber reports
roughly 4,000 services on 3 million cores. In 2025, Apache moved
[Mesos to the Attic][attic].

How did the people deploying these services change their deployment
definitions? According to Uber, they didn’t have to do anything. They
were already using an internal system called Up, which picked the cluster
for each service. The infrastructure team added Kubernetes clusters and
gradually moved services over to them.

There’s a detail in [Uber’s write-up][uber] that I particularly liked.
If an application segfaulted on Mesos, the developer could go to Up and
get the core dump, even after the container had exited. How do we get
the core dump once Kubernetes has deleted the pod and cleaned up its
local storage?

To keep this functionality, Uber added a sidecar to the pod and a daemon
on the host. When the application exits, the daemon compresses the files
and uploads them to a blob store. All this to keep a link to a core
dump in a web interface!

### Agents: a worker that mostly waits

Let’s say we now have a coding agent working on the build failures. It
edits a file, runs the compiler, sends the error message to a model and
waits. When the reply comes back, we’d like to have the source tree and
the intermediate object files handy. Do we need to keep a pod around
while we wait?

With [Agent Sandbox][sandbox], we can create a `Sandbox` object. Each
active sandbox has its own pod. We can use persistent storage and keep
a pool of sandboxes ready to use. How many sandboxes we need per agent
is up to us.

[Agent Substrate][substrate] takes a different approach. In our example,
we’d represent each coding agent as an actor. Substrate keeps a record
for each actor in PostgreSQL and has [its own scheduler][architecture].
When we suspend an actor, we can save its state and free up the worker.
When we resume it, the scheduler picks an available worker.

Now say we have a million of these agents. Are we running a million
agents on Kubernetes? How many of them does Kubernetes know about?

If we run `kubectl get pods`, we’ll see the worker pods. To find out
which of our million agents are running, we have to ask Substrate.

We’re back to two levels of scheduling. With Mesos, the framework got
an offer for resources on a machine. In this case, Kubernetes has already
scheduled the worker pods by the time Substrate has to find a worker for
our agent.

{{< diagram src="fig-two-levels.svg" alt="Mesos offers resources to Marathon. With Agent Substrate, Kubernetes places the worker pods and Substrate picks a worker for each actor." caption="Marathon picked a task for a machine. Substrate picks a worker pod for an actor." >}}

On December 17, 2026, [Google published two benchmarks][benchmark] of
Agent Substrate on GKE. In the same post, Google mentions that Nous
Research and SPIRITT use Substrate in production.

| Experiment | What Google reported |
| --- | --- |
| Burst of launches with ephemeral database settings | One million concurrent sandboxes in less than 28 seconds |
| Simulated multi-turn reinforcement learning with durable commits | 1.01 million active sandboxes on 628 VMs. The 99th percentile for resume on the same node was 590 ms. |

For our coding agent, I’m more interested in the 590 ms. Why “on the
same node”? The worker can use a [local copy of the snapshot][architecture]
and save a round trip to object storage. I’d like to see how long it
takes to resume on a different node, e.g. after we drain the machine
that has the local copy.

Kubernetes is also changing. With the [Dynamic Containers feature][k138]
(alpha in v1.38), we can add and remove containers in an eligible running
Linux pod. This gives us another way to start a short-lived task without
having to schedule a new pod for it.

### Which instance gets the next request?

In the meantime, our agent has sent another request to the model. We
have two instances of the model running. One has already processed
most of the prompt and still has the corresponding entries in its
key-value cache. Can we send the request to that instance? What if
there are another 100 requests waiting there?

The router in [llm-d][llmd] can take both the cached prefix and the
load into account. Kubernetes may have placed the pods on the GPU nodes
hours ago. The router makes a decision for each request.

Do we need Kubernetes to serve the model? [vLLM][vllm] supports multi-node
inference with Ray or Python multiprocessing. We can also deploy
[Ray Serve][ray] directly on VMs.

[Modal][modal] is an interesting example. They run the routing proxies
on Amazon EKS and use their own scheduler and runtime for the containers
that run the user’s code. If I deploy a model on Modal, how do I answer
the question “Do you use Kubernetes?”

## Who decides what the workers can talk to?

A build worker has to fetch the sources and upload the binaries to our
artifact store. It has no reason to talk to the other workers, or to
the database of some other team.

Let’s start with the upload. We run three copies of the artifact
store. Which address do we give our workers?

With [Nomad’s default networking][nomadnet], we’d use the address of
the machine an allocation runs on and a port assigned by Nomad. With
Docker’s [routing mesh][routingmesh], we can connect to the published
port on any node of the swarm.

In Kubernetes, each pod on the [pod network][netmodel] gets its own
IP address. Two pods can talk to each other without address translation.

On Linux we typically use a [Container Network Interface][cni] (CNI)
plugin to set up the pod’s network. CNI didn’t start in Kubernetes
either. CoreOS proposed it for their own container runtime. In January
2016, [a post on the Kubernetes blog][libnetwork] explained why
Kubernetes picked CNI over Docker’s network drivers. One of the reasons was that
we could wrap a CNI plugin in a shell script.

### What happens when we replace a pod?

The new pod may well get a different address. We put a
[ClusterIP Service][service] in front of the three pods of the artifact
store and give the workers the name of the Service. They resolve the
name to the same IP address throughout the rollout.

How does a packet sent to that address get to one of the three pods?

On Linux, `kube-proxy` still uses [iptables by default][virtualips].
For the first packet of a new connection, the kernel goes through the
Service rules one by one until it finds a match. With 10,000 Services,
it may have to go through thousands of rules for a single connection.

With [nftables][nft], the kernel looks up the Service in a map. IPVS
was another option, [deprecated in v1.35][ipvs]. With [Cilium][kpr], we
can leave out `kube-proxy` altogether and use eBPF programs.

{{< diagram src="fig-service-paths.svg" alt="The same ClusterIP Service can use iptables, IPVS, nftables or eBPF on the node." caption="We can switch from iptables to nftables without changing the Service definition." >}}

### Who can talk to whom?

Let’s allow the workers to upload the binaries. We’ll assume that the
[network plugin enforces NetworkPolicy][netpol] and that no other
NetworkPolicy selects our workers. With [Flannel][flannel] on its own,
for instance, we could create the policy and it would have no effect.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: build-workers
  namespace: builds
spec:
  podSelector:
    matchLabels:
      app: build-worker
  policyTypes: [Ingress, Egress]
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: artifacts
          podSelector:
            matchLabels:
              app: artifact-store
      ports:
        - protocol: TCP
          port: 443
```

Have a look at the indentation of `podSelector` under `to`. We want
the pods labeled `app: artifact-store` in the `artifacts` namespace.
Both selectors go in the same list entry. If we used two entries, we’d
allow connections to *all* pods in `artifacts` and to any pod labeled
`app: artifact-store` in `builds`.

If a policy selects the store, it has to allow the incoming connection
as well. We don’t need an extra rule for the replies.

We haven’t allowed other pods to open a connection to a worker. Traffic
to and from the worker’s own node is an exception. If another policy
also selects the worker, the rules add up. A connection is allowed if
either policy allows it in that direction.

{{< diagram src="fig-network-policy.svg" alt="A worker in builds can open a TCP connection to an artifact-store pod in artifacts on port 443. It can’t connect to the Internet, and other pods can’t open a connection to it." caption="The worker can connect to the artifact store on TCP port 443." >}}

Can we run a build yet? If we use CoreDNS pods for name resolution,
we haven’t even allowed the DNS lookup for the Service. We still need
to reach the queue and fetch the sources.

We keep the sources on `github.com`. How do we put that in the
policy? We can specify an IP address range in a NetworkPolicy, but
there’s no field for a hostname. [Cilium][fqdn] lets us do this in a
`CiliumNetworkPolicy`.

### What about the agents?

Our coding agent runs commands we haven’t read. Where should it be able
to connect?

With a `SandboxTemplate` in Agent Sandbox, the controller manages the
network policy by default (`networkPolicyManagement` is `Managed`).
What happens if we don’t supply a policy?

The [policy the controller creates][sandboxnet] lets the sandbox reach
the public Internet. It blocks access to private addresses and the cloud
metadata server. It only allows incoming connections from the sandbox
router.

With [Agent Substrate on GKE][substratedocs] we have to explicitly
allow an external hostname before our actor can connect to it.

We have two agents on the same worker, and only one of them should
fetch the sources from `github.com`.

Each actor has a [private network][actornet] inside its sandbox.
Neither gets a separate Kubernetes pod IP. We can select the worker
pod with a NetworkPolicy, but how do we tell the two actors apart?
Substrate’s [egress gateway][architecture] checks which actor opened
the connection and applies that actor’s rules.

{{< diagram src="fig-policy-enforcement.svg" alt="One sandbox per pod lets the network plugin apply a policy to each sandbox. When actors share a worker pod, Substrate’s gateway can still distinguish them." caption="The network plugin applies rules per pod. Substrate’s gateway applies them per actor." >}}

We see the same pattern on a developer’s laptop. In [Brig][brig], another
project I work on, a short file lists the hosts an agent can connect to,
and a gateway outside the sandbox enforces it.

Kubernetes is changing here as well. In v1.38, we can ask for a pod with
[no network at all][isolated], apart from loopback (alpha).

## Which kernel runs the code?

Back to the virtualization argument. We have quite a few VMs we’d
like to keep running. Following the changes in VMware’s
licensing, [some organizations][techtarget] started looking for a new
place to run them.

In a [January 2026 survey by CloudBolt][cloudbolt] of 302 IT
decision-makers in North America, 86% reported reducing their use of
VMware. Only 4% had moved off VMware completely.

[OpenStack][openstack] is still around. The number of cores reported in
production in the OpenStack user survey went from more than 25 million in
[2021][os21] to 40 million in [2022][os22] and more than 55 million in
[2025][os25].

If we already have a Kubernetes cluster, we can use [KubeVirt][kubevirt]
to manage VMs alongside our containers. KubeVirt became a
[CNCF Graduated project in November 2026][graduation]. [Cloudflare][cloudflare]
has a nice write-up on why they needed VMs on their shared bare-metal
Kubernetes clusters.

Now, why would we go to all the trouble of packaging our application
in a container and then start a VM to run it?

Consider our build service again. A contributor opens a pull request
and our CI picks it up. Who wrote the Makefile we’re about to execute?
Do we want this build to share a kernel with everybody else’s builds?
I’d ask the same question about the commands our coding agent generates.

[gVisor][gvisor] implements a large part of the Linux system call
interface in user space. With [Kata Containers][kata] we can run the
containers of a pod in a VM with a separate guest kernel. For instance,
[AKS Pod Sandboxing][aks] uses Kata with Cloud Hypervisor as the virtual
machine monitor. [Cloud Run][run] uses gVisor in its first-generation
execution environment and a microVM in the second. With [urunc][urunc],
the image carries the guest itself, a unikernel or a small Linux, and
the runtime boots it in a microVM.

Note the difference from KubeVirt. There, the VM is the workload, with
its own disks and operating system. Here, the VM is a boundary around a
container. We still deploy an image in a pod.

{{< diagram src="fig-which-kernel.svg" alt="A container calls the host kernel. With gVisor, a kernel in user space handles the calls. In a microVM, a guest kernel does." caption="The host kernel, gVisor or the guest kernel handles the system calls of the application." >}}

### A small example with urunc

I work on urunc, so let me use an example from that project.

The [Agent Sandbox example][uruncdemo] uses a Python application that
accepts a command over HTTP, runs it and returns the output. We’d like
to run it in a microVM. What do we have to change?

We leave the Python code alone. When we build the OCI image, we
package a Linux kernel and `urunit`, the init of the guest, along with
the application. On the node we need KVM, QEMU and a container runtime
configured to use urunc.

Once we’ve built the image and set up the [RuntimeClass][runtimeclass],
we select urunc with one line in the pod template.

```yaml
spec:
  podTemplate:
    spec:
      runtimeClassName: urunc
```

Here we create a standalone `Sandbox`. The policy that the controller
creates for a `SandboxTemplate` doesn’t apply. The [example][uruncdemo]
sets `spec.service` to `true`, so the controller creates a headless
Service called `urunc-example`.

{{< diagram src="fig-urunc-sandbox.svg" alt="On the node, urunc starts QEMU, which boots a microVM with a Linux kernel, urunit and the Python application. A client pod reaches the application over HTTP." caption="We send `uname -r` over HTTP. The Python server runs it inside the VM." >}}

From a client pod in the same namespace we can now ask the Python
application to run `uname -r` for us.

```sh
kubectl run client --rm -it --image=curlimages/curl --restart=Never -- \
  curl -s -X POST http://urunc-example:8888/execute \
  -H 'Content-Type: application/json' -d '{"command":"uname -r"}'
```

Here’s the output from the [example][uname].

```json
{"stdout":"6.18.0urunc\n","stderr":"","exit_code":0,"timed_out":false}
```

We can check which node runs the sandbox and compare it with the
kernel version on that node.

```sh
kubectl get pods -l sandbox=urunc -o wide
kubectl get nodes -o wide
```

Why go through the Python application? Couldn’t we just use `kubectl exec`?

urunc doesn’t support `kubectl exec` yet. `urunit` starts our
application, and there’s nothing else in the guest that could start a
second process for us. In this example the Python application itself
gives us a way to run the command.

## So, what do we bet on?

Here’s what we kept and what changed for each of the four questions.

| Question | What we kept | What changed |
| --- | --- | --- |
| Who keeps the workers running? | The number of instances we ask for | How the system replaces a failed worker and adds machines |
| Who picks the machine? | Two levels of scheduling | Mesos offered resources on a machine. Substrate chooses from a pool of worker pods. |
| Who decides what the workers can talk to? | The Service and the policy on pod labels | How we forward packets and where we enforce rules for individual agents |
| Which kernel runs the code? | The OCI image format and the pod template | What we put in the image and which runtime we select |

In the [2025 CNCF survey][cncf25], 82% of container users said they ran
Kubernetes in production. The corresponding figures were 66% in 2023
and 80% in 2024. The samples differ from year to year. Even if we asked
exactly the same people every year, I’m not sure this would settle our bet.

There’s a catch in my original argument. If we do a good job of
hiding the orchestrator from the application developer, we also make
it easier to replace it. Uber did exactly that with Mesos.

How many developers at Uber had to learn Kubernetes the day their
service moved over from Mesos? Someone did have to make sure they
could still download a core dump.

I wonder how many of us would have thought of this when we started
listing our requirements.

One of my friends bets Kubernetes won’t be mainstream in 2031. I’d still
bet against him. My guess is that quite a few of us will be running
Kubernetes in five years and that fewer of us will have to deal with
the Kubernetes API to deploy an application.

I’d like to ask the same people two questions then.

1. Does your application run on Kubernetes?
2. When was the last time you had to write a pod spec to deploy it?

I’m curious to see how many people answer “yes” to the first question
and “never” to the second one.

[azure2010]: https://learn.microsoft.com/en-us/archive/msdn-magazine/2010/january/cloud-patterns-designing-services-for-microsoft-azure
[azurepackage]: https://learn.microsoft.com/en-us/previous-versions/azure/cloud-services/cloud-services-model-and-package
[azurefabric]: https://learn.microsoft.com/en-us/archive/msdn-magazine/2015/september/microsoft-azure-fault-tolerance-pitfalls-and-resolutions-in-the-cloud
[marathonapp]: https://github.com/d2iq-archive/marathon/blob/master/docs/docs/application-basics.md
[rc]: https://kubernetes.io/docs/concepts/workloads/controllers/replicationcontroller/
[k016]: https://kubernetes.io/blog/2015/05/kubernetes-release-0160/
[rs]: https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/
[deployment]: https://kubernetes.io/docs/concepts/workloads/controllers/deployment/
[k12]: https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.2.md
[k19]: https://kubernetes.io/blog/2017/12/kubernetes-19-workloads-expanded-ecosystem/
[cfengine]: https://docs.cfengine.com/docs/archive/manuals/cf-manuals/cf3-reference.html
[opsware]: https://en.wikipedia.org/wiki/Opsware
[eucalyptus]: https://github.com/eucalyptus/eucalyptus
[nova]: https://docs.openstack.org/nova/latest/user/architecture.html
[cfn]: https://aws.amazon.com/cloudformation/
[heat]: https://docs.openstack.org/heat/latest/
[docker]: https://opencontainers.org/about/overview/
[marathon]: https://github.com/d2iq-archive/marathon
[swarm]: https://docs.docker.com/engine/swarm/
[drivers]: https://developer.hashicorp.com/nomad/docs/job-declare/task-driver
[drift]: https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-stack-drift.html
[changeset]: https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/drift-aware-change-sets.html
[borg]: https://storage.googleapis.com/gweb-research2023-media/pubtools/pdf/44843.pdf#page=13
[crd]: https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/
[kubevirt]: https://kubevirt.io
[migration]: https://kubevirt.io/user-guide/compute/live_migration/
[vmotion]: https://blogs.vmware.com/cloud-foundation/2019/07/09/the-vmotion-process-under-the-hood/
[keda]: https://keda.sh/docs/2.21/concepts/scaling-deployments/
[cncf24]: https://www.cncf.io/wp-content/uploads/2025/04/cncf_annual_survey24_031225a.pdf#page=16
[cncf25projects]: https://www.cncf.io/wp-content/uploads/2026/01/CNCF_Annual_Survey_Report_final.pdf#page=18
[nodes]: https://kubernetes.io/docs/concepts/cluster-administration/node-autoscaling/
[polling]: https://keda.sh/docs/2.21/reference/scaledobject-spec/
[deletion]: https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/#pod-deletion-cost
[jobs]: https://keda.sh/docs/2.21/concepts/scaling-jobs/
[datadog]: https://www.datadoghq.com/state-of-containers-and-serverless/
[karpenter]: https://karpenter.sh
[mesos]: https://www.usenix.org/legacy/publications/login/2011-08/openpdfs/Hindman.pdf#page=3
[uber]: https://www.uber.com/blog/migrating-ubers-compute-platform-to-kubernetes-a-technical-journey
[attic]: https://attic.apache.org/projects/mesos.html
[sandbox]: https://agent-sandbox.sigs.k8s.io/docs/
[substrate]: https://www.cncf.io/projects/agent-substrate/
[architecture]: https://ate.dev/docs/concepts/architecture/
[benchmark]: https://cloud.google.com/blog/topics/ai-infrastructure/scaling-agent-substrate-on-gke-1m-rl-sandboxes-in-28s
[k138]: https://kubernetes.io/blog/2026/12/16/kubernetes-v1-38-release/
[llmd]: https://github.com/llm-d/llm-d
[vllm]: https://docs.vllm.ai/en/latest/serving/parallelism_scaling/
[ray]: https://docs.ray.io/en/latest/serve/advanced-guides/deploy-vm.html
[modal]: https://modal.com/blog/serverless-servers
[nomadnet]: https://developer.hashicorp.com/nomad/docs/networking
[routingmesh]: https://docs.docker.com/engine/swarm/ingress/
[netmodel]: https://kubernetes.io/docs/concepts/services-networking/
[cni]: https://github.com/containernetworking/cni
[libnetwork]: https://kubernetes.io/blog/2016/01/why-kubernetes-doesnt-use-libnetwork/
[service]: https://kubernetes.io/docs/concepts/services-networking/service/
[virtualips]: https://kubernetes.io/docs/reference/networking/virtual-ips/
[nft]: https://kubernetes.io/blog/2025/02/28/nftables-kube-proxy/
[ipvs]: https://kubernetes.io/blog/2026/11/16/ipvs-removal/
[kpr]: https://docs.cilium.io/en/stable/network/kubernetes/kubeproxy-free/
[netpol]: https://kubernetes.io/docs/concepts/services-networking/network-policies/
[flannel]: https://github.com/flannel-io/flannel/blob/master/README.md
[fqdn]: https://docs.cilium.io/en/stable/security/dns/
[sandboxnet]: https://github.com/kubernetes-sigs/agent-sandbox/blob/main/extensions/api/v1beta1/sandboxtemplate_types.go
[substratedocs]: https://docs.cloud.google.com/kubernetes-engine/ai-ml/about-agent-substrate
[actornet]: https://ate.dev/docs/guides/egress-traffic/
[isolated]: https://www.kubernetes.dev/resources/keps/6313/
[brig]: https://www.brig.sh/
[techtarget]: https://www.techtarget.com/searchitoperations/news/366643085/Enterprises-fleeing-Broadcom-move-to-OpenShift-Virtualization
[cloudbolt]: https://www.cloudbolt.io/cii-report-the-mass-exodus-that-never-was/
[openstack]: https://www.openstack.org
[os21]: https://www.openstack.org/blog/2021-openinfra-annual-report-openstack/
[os22]: https://www.openstack.org/user-survey/2022-user-survey-report
[os25]: https://openinfra.org/annual-report/2025/
[graduation]: https://www.cncf.io/announcements/2026/11/10/cloud-native-computing-foundation-announces-kubevirt-graduation/
[cloudflare]: https://blog.cloudflare.com/leveraging-kubernetes-virtual-machines-with-kubevirt/
[gvisor]: https://gvisor.dev/docs/
[kata]: https://katacontainers.io/
[aks]: https://learn.microsoft.com/en-us/azure/aks/concepts-pod-sandboxing
[run]: https://docs.cloud.google.com/run/docs/configuring/execution-environments
[urunc]: https://urunc.io/
[uruncdemo]: https://urunc.io/tutorials/agent-sandbox/
[runtimeclass]: https://kubernetes.io/docs/concepts/containers/runtime-class/
[uname]: https://urunc.io/tutorials/agent-sandbox/#use-the-sandbox
[cncf25]: https://www.cncf.io/wp-content/uploads/2026/01/CNCF_Annual_Survey_Report_final.pdf#page=11
