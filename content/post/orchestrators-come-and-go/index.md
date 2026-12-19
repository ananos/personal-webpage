---
title: Orchestrators come and go, the abstractions stay
date: 2026-12-19
profile: false
summary: >-
  A discussion among friends on whether Kubernetes will still be mainstream in
  five years, and a look at what we kept and what we swapped each time we
  changed the software underneath our applications.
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

What I found is fairly simple. The abstractions evolve, and we keep the
ones that prove useful. Our needs change, so the software that implements
these abstractions gets swapped.

To show what I mean, I’ll go through four questions.

1. Who makes sure our workers keep running?
2. Who picks the machine they run on?
3. Who decides what they can talk to?
4. Which kernel runs their code?

Each section ends with what we kept and what we swapped. There’s also a
short list of the tools at the end, for reference.

{{< figure src="fig-timeline.svg" alt="Opsware 1999, vSphere 2003, Mesos 2009, Azure Cloud Services 2010, CloudFormation 2011, Docker 2013, Kubernetes 2014 and Agent Substrate 2026, each with the abstraction it brought." caption="Some of the tools in this post and what each one left us with. The spacing is not to scale." >}}

## Workers: the instance count

Let us consider a simple use-case. We have a queue of build requests and
ten workers. Each worker picks up a request, builds the application and
uploads the binaries.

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

{{< figure src="fig-instance-count.svg" alt="Azure Cloud Services, Marathon on Mesos and a Kubernetes Deployment each take a number of instances." caption="The instance count in Azure Cloud Services, Marathon and a Kubernetes Deployment." >}}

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

{{< figure src="fig-rollout.svg" alt="Four steps: the old ReplicaSet goes from ten pods to eight and then to none, while the new one goes from none to two, four and ten." caption="A rolling update of ten workers with two extra pods and none unavailable." >}}

Changing the number of replicas from ten to twenty doesn’t trigger a
rollout. Changing the image in the pod template does.

The Deployment itself was [alpha in 1.1 and beta in 1.2][k12]. It became
[stable in 1.9][k19], in December 2017.

### What we already had before Kubernetes

I ended up with the following list. Some of these tools are still very
much in use.

| What we wanted to do | Earlier examples | What we specified |
| --- | --- | --- |
| Keep a set of machines configured the same way | [CFEngine][cfengine], [Opsware][opsware] | The configuration policy |
| Provision a VM without asking someone to pick a server | [Eucalyptus][eucalyptus], [OpenStack Nova][nova] | An image, a machine type and a network |
| Create a network, a VM and a volume in the right order | [CloudFormation][cfn], [OpenStack Heat][heat] | The resources and their dependencies |
| Package the application with its dependencies | [Docker][docker] | A container image |
| Keep a service up across several machines | [Marathon][marathon] on Mesos, [Docker Swarm][swarm] | The application and the number of instances |
| Run a mix of containers, Java applications and VMs | [Nomad][drivers] | A task and the driver that runs it |

Say we change a resource behind CloudFormation’s back. We can ask
CloudFormation to [detect the change][drift]. For supported resources,
we can also apply a [drift-aware change set][changeset] to bring the
resource back in sync with the template.

When we deleted a pod earlier, did we have to reapply the manifest?
The ReplicaSet controller keeps comparing the number of pods we asked
for with the number it finds and acts on the difference. This is called
reconciliation. It also predates Kubernetes, as the authors of
[Borg, Omega, and Kubernetes][borg] explain.

What I particularly like about Kubernetes is that we can add
[our own resource and controller][crd] and use the same mechanism.
For instance, with [KubeVirt][kubevirt] installed, we can ask Kubernetes
to run a VM. We can even ask it to [move the running VM to a different
node][migration].

**What we kept:** the instance count, the declarative definition and the
container image. **What we swapped:** who watches the running system. In
Kubernetes a controller does this all the time, and we can write our own.

### Scaling the workers with the queue

Back to our builds. Why keep ten workers around when the queue is empty?

We can use [KEDA][keda] to scale the Deployment down to zero. In the
CNCF surveys, 16% of respondents to the question on graduated projects
reported using KEDA in production in [2024][cncf24] and 22% in
[2025][cncf25projects].

When a request shows up, KEDA activates the first replica. From then on,
the Horizontal Pod Autoscaler (HPA) can adjust the replica count based on
the queue length. If the scheduler can’t find a machine for a new pod, a
[node autoscaler][nodes] such as Cluster Autoscaler or Karpenter can
provision more capacity.

{{< figure src="fig-scaling-loops.svg" alt="KEDA, the HPA, the ReplicaSet controller, the scheduler and a node autoscaler, one after the other." caption="The control loops between a queued request and a running worker." >}}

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

The last box in the figure has already been swapped once. Cluster
Autoscaler resizes groups of identical machines. Karpenter looks at the
pending pods and launches machines that fit them. In
[Datadog’s report][datadog], which covers their own customers, Karpenter
went from about 11% of the nodes to about 34% in two years. Cluster
Autoscaler went from about 40% to 25%.

**What we kept:** “more requests in the queue, more workers”. **What we
swapped:** the component that adds the machines. Our Deployment didn’t
change.

## Scheduling: two levels, again

Who picks the machine our worker runs on?

[Mesos][mesos] had a pretty straightforward way of sharing a cluster.
It would offer a framework, say Marathon, a number of CPUs and some memory
on a particular machine. Marathon could accept the offer and decide which
of its tasks to run there, or decline it. Another framework could use the
same cluster to schedule batch jobs.

In July 2024, [Uber finished migrating its shared stateless services][uber]
from Mesos to Kubernetes. To give you an idea of the scale, Uber reports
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

[Agent Substrate][substrate] takes a different approach. In this example,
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

{{< figure src="fig-two-levels.svg" alt="Mesos offers resources to Marathon. With Agent Substrate, Kubernetes places the worker pods and Substrate picks a worker for each actor." caption="Two levels of scheduling, in Mesos and in Agent Substrate on Kubernetes." >}}

On December 17, 2026, [Google published the results][benchmark] of two
experiments with Agent Substrate on GKE and named Nous Research and
SPIRITT as production users. The distinction between the two experiments
is quite important.

| Experiment | What Google reported |
| --- | --- |
| Burst of launches with ephemeral database settings | One million concurrent sandboxes in less than 28 seconds |
| Simulated multi-turn reinforcement learning with durable commits | 1.01 million active sandboxes on 628 VMs. The 99th percentile for resume on the same node was 590 ms. |

The first number tells us how fast we can start the sandboxes. For our
coding agent, I’m more interested in the 590 ms. Why “on the same node”?
The worker can use a [local copy of the snapshot][architecture] and save
a round trip to object storage. I’d be very interested to see the same
measurement when we have to resume on a different node, e.g. after
draining the machine that has the local copy.

Kubernetes is also changing. With the [Dynamic Containers feature][k138]
(alpha in v1.38), we can add and remove containers in an eligible running
Linux pod. This gives us another way to start a short-lived task without
having to schedule a new pod for it.

### Model serving: an instance per request

In the meantime, our agent has sent another request to the model. Say
we have two instances of the model running. One has already processed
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

**What we kept:** two levels of scheduling. Mesos had them in 2009.
**What we swapped:** what the lower level hands over. Mesos offered
resources. Kubernetes hands over pods it has already placed.

## Networking: one address per pod

Who decides what our workers can talk to?

A build worker has to fetch the sources and upload the binaries to our
artifact store. It has no reason to talk to the other workers, or to
the database of some other team.

Let’s start with how we reach a worker in the first place. With
[Nomad’s default networking][nomadnet], a task uses the address of the
machine it runs on, and Nomad assigns it a port. In Docker Swarm, the
[routing mesh][routingmesh] publishes a port on every node of the
cluster and forwards the request to a container.

Kubernetes asks for something simpler to reason about. Every pod gets
[its own address][netmodel], and pods can reach each other without
address translation. How this happens on a node is not Kubernetes’
business. A plugin takes care of it, through the
[Container Network Interface][cni] (CNI).

CNI didn’t start in Kubernetes either. CoreOS proposed it for their own
container runtime. In January 2016, [a post on the Kubernetes blog][libnetwork]
explained why Kubernetes went with CNI and not with Docker’s network
drivers. Among other reasons, a CNI plugin needs no daemon and we can
wrap it in a shell script. CNI has been a [CNCF project][cnicncf] since
2017, and Mesos and Nomad support it as well.

### A stable address for ten pods that come and go

Our workers come and go, and so do their addresses. A Service gives us
one address for whichever pods are running. On each node, something has
to forward the traffic for that address to one of the pods.

For years, `kube-proxy` did this with iptables rules. It’s
[still the default][virtualips]. The number of rules grows with the
number of Services and pods, and the kernel checks them one after the
other. The [nftables mode][nft] looks the Service up in a map. IPVS was
another option, [deprecated in v1.35][ipvs]. With
[Cilium][kpr], we can drop `kube-proxy` altogether and do the same job
with eBPF programs.

{{< figure src="fig-service-paths.svg" alt="A Service on top and four implementations below: iptables, IPVS, nftables and eBPF." caption="One Service definition and four ways to implement it on a node." >}}

How many times did we have to change the Service definition of our
workers? Not once.

### Who can talk to whom

Back to our question. This is what we’d write for the build workers.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: build-workers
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
      ports:
        - port: 443
```

Nobody can connect to a worker. A worker can connect to the pods in
the `artifacts` namespace on port 443. (We’d also have to allow DNS.)

{{< figure src="fig-network-policy.svg" alt="The build worker can reach the artifact store. Its connections to the Internet and the connections from other pods are blocked." caption="What the policy of the build workers allows." >}}

The idea is not new. In OpenStack, a [security group][secgroups] is a
set of firewall rules attached to the port of a VM. What changed is how
we select the workloads. We don’t list addresses. We select pods by
their labels, so the policy keeps up with the workers as they come and
go.

NetworkPolicy has been [stable since Kubernetes 1.7][k17], in June 2017.
There’s a catch, though. Kubernetes stores the policy, and
[the network plugin enforces it][netpol]. With a plugin that doesn’t
implement it, say [Flannel][flannel] on its own, we can create the
object above and nothing happens.

There are also things we can’t write. We can only allow traffic. We
can’t deny it explicitly, set a default for the whole cluster or log
the connections we blocked. And how do we let the worker reach
`github.com` to fetch the sources? We’d need a rule with a name in it,
not an address. [Cilium][fqdn] has one, and so do some of the managed
offerings. Upstream, the cluster-wide rules live in a separate
[ClusterNetworkPolicy][cnp] resource, which is still not part of
Kubernetes itself.

Which plugin do people use? [Cilium][ciliumgrad] became a CNCF Graduated
project in October 2023. GKE’s [Dataplane V2][dpv2] and
[Azure CNI Powered by Cilium][azurecilium] are both built on it. The
[AWS VPC CNI][vpccni] gives each pod an address from the VPC. In a
[survey by Isovalent][isovalent], the company behind Cilium, 60% of the
232 respondents used Cilium, 25% Calico and 23% the AWS VPC CNI. I
couldn’t find a number for how many clusters use NetworkPolicy at all.

The same goes for traffic coming in from outside. Ingress became
[stable in 1.19][ingress119], in August 2020. [Gateway API][gwapi]
reached 1.0 in October 2023. In November 2025, the Kubernetes project
[announced][ingressnginx] that maintenance of ingress-nginx, a widely
used Ingress controller, would stop in March 2026.

### What about the agents?

Our coding agent runs commands we haven’t read. Where should it be able
to connect?

In Agent Sandbox, the [default policy][sandboxnet] lets a sandbox reach
the public Internet and blocks the private address ranges and the cloud
metadata server. In Agent Substrate, an actor
[can’t make any outbound connection][substratedocs] unless we allow
the hostname.

There’s an interesting detail here. A Substrate actor has no pod and no
address of its own. Many actors share a worker pod, so a NetworkPolicy
on that pod can’t tell them apart. Substrate enforces the rules in its
own gateway. We’ve seen this before: `kubectl` shows us the workers and
their policy, and we have to ask Substrate about the agents.

{{< figure src="fig-policy-enforcement.svg" alt="A sandbox pod has its own address and the network plugin enforces its policy. Actors share a worker pod, and the Substrate gateway enforces the rules for each actor." caption="Where the rules of an agent are enforced, with a pod per sandbox and with Agent Substrate." >}}

We see the same pattern on a developer’s laptop. In [Brig][brig], another
project I work on, a short file lists the hosts an agent can connect to,
and a gateway outside the sandbox enforces it.

Kubernetes is changing here as well. In v1.38, we can ask for a pod with
[no network at all][isolated], apart from loopback (alpha).

**What we kept:** an address per pod, a Service in front of them and a
policy we write against labels. **What we swapped:** the code that
forwards the packets (twice), the way traffic gets in from outside and,
for agents, the place where the policy is enforced.

## Isolation: which kernel runs my code?

Back to the virtualization argument. On the one hand, we have quite a
few VMs we’d like to keep running. Following the changes in VMware’s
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

On the other hand, we’ve gone to quite some trouble to package our
application in a container, only to start a VM to run it in!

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

{{< figure src="fig-which-kernel.svg" alt="A container calls the host kernel. With gVisor, a kernel in user space handles the calls. In a microVM, a guest kernel does." caption="Which kernel handles the system calls of the application." >}}

What do we have to change in the application to use one of these runtimes?

### A small example with urunc

I work on urunc, so let me use an example from that project.

The [Agent Sandbox example][uruncdemo] uses a Python application that
accepts a command over HTTP, runs it and returns the output. We’d like to
run the application in a microVM. We keep the Python code as is. We
package a Linux kernel and the guest’s init (`urunit`) with the
application and use QEMU to boot the guest.

In the `Sandbox` definition, the interesting bit is in the pod template.

```yaml
spec:
  podTemplate:
    spec:
      runtimeClassName: urunc
```

[RuntimeClass][runtimeclass] selects a runtime configuration on the node.
For this example we need KVM, urunc and the corresponding RuntimeClass.
The [walkthrough][uruncdemo] includes instructions for building the
image and creating the sandbox.

{{< figure src="fig-urunc-sandbox.svg" alt="On the node, urunc starts QEMU, which boots a microVM with a Linux kernel, urunit and the Python application. A client pod reaches the application over HTTP." caption="The sandbox of the example. The guest runs a kernel, an init and our application." >}}

With the sandbox up and running, we can ask the Python application to
run `uname -r` for us. From the same namespace, we run the following
command.

```sh
kubectl run client --rm -it --image=curlimages/curl --restart=Never -- \
  curl -s -X POST http://urunc-example:8888/execute \
  -H 'Content-Type: application/json' -d '{"command":"uname -r"}'
```

Here’s the output from the [example][uname].

```json
{"stdout":"6.18.0urunc\n","stderr":"","exit_code":0,"timed_out":false}
```

We can check which node runs the sandbox and compare the above with
the kernel version on that node.

```sh
kubectl get pods -l sandbox=urunc -o wide
kubectl get nodes -o wide
```

Why go through the Python application to run `uname`? Why don’t we use
`kubectl exec`?

Well, have a look at the figure again. The guest runs a kernel, an init
and our application. urunc puts nothing of its own in there. This is by
design. The guest stays small, and there’s no extra component inside it
for someone to attack.

`kubectl exec` needs something inside the sandbox to start a second
process. In this guest there’s no such component. If we want to run a
command, the application has to offer a way to do it, as our Python
server does.

So, we deploy the application with the same Kubernetes tools. What we
can do with it once it’s running depends on what we put in the guest.

I wonder how many of us would have included “I should be able to get
a shell” or “I should be able to retrieve a core dump” in the list of
requirements we started with.

**What we kept:** the container image and the pod definition. **What we
swapped:** the kernel under the application, with one line in the pod
template. A shell in the guest becomes a choice we make when we build
the image.

## So, what do we bet on?

Here’s the short version of the four sections.

| Question | What we kept | What we swapped |
| --- | --- | --- |
| Who keeps the workers running? | The instance count and the image | Who watches the running system, and who adds the machines |
| Who picks the machine? | Two levels of scheduling | What the lower level hands over to the upper one |
| Who decides what they talk to? | An address per pod, a Service, a policy on labels | The code that forwards the packets, and where the policy is enforced |
| Which kernel runs the code? | The image and the pod definition | The kernel, with one line in the pod template |

In the [2025 CNCF survey][cncf25], 82% of container users said they ran
Kubernetes in production. The corresponding figures were 66% in 2023
and 80% in 2024. The samples differ from year to year. Even if we asked
exactly the same people every year, I’m not sure this would settle our bet.

For instance, the day Uber finished moving its stateless services to
Kubernetes, how many more application developers had to learn how to
use it?

There’s a catch in my original argument. If we do a good job of
hiding the orchestrator from the application developer, we also make
it easier to replace it. Uber did exactly that with Mesos.

One of my friends bets Kubernetes won’t be mainstream in 2031. I’d still
take the bet. My guess is that quite a few of us will be running
Kubernetes in five years and that fewer of us will have to deal with
the Kubernetes API to deploy an application.

I’d like to ask the same people two questions then.

1. Does your application run on Kubernetes?
2. When was the last time you had to write a pod spec to deploy it?

I’m curious to see how many people answer “yes” to the first question
and “never” to the second one.

## For reference: the tools

A short list of the tools mentioned above, with what each one was good
at and where it fell short. The adoption column has the best number I
could find, and says so when the number comes from the vendor.

| Tool | What it did | Adoption | Good at | Fell short |
| --- | --- | --- | --- | --- |
| [Opsware][opsware] (1999) | Provisioned and patched servers from a central policy | 350 large customers in 2007 ([HP’s filing][opswarefiling]) | One model for Windows, Unix and Linux | A person still picked the machine |
| [vSphere][vsphere] (2001) | Pooled hosts and moved running VMs between them | 300,000 customers ([Broadcom’s CEO, 2025][vmwarecustomers]) | Live migration, a huge ecosystem | The unit is a VM, and the license changed |
| [Eucalyptus][eucalyptus] (2008) | Private clouds with the AWS API | No figure; the repository is archived | Existing AWS tools worked | Followed an API someone else controlled |
| [OpenStack][openstack] (2010) | A self-service API for VMs, networks and storage | 55 million cores in production ([2025 survey][os25]) | Open governance, very large deployments | Many services to operate and upgrade |
| [Azure Cloud Services][azurepackage] (2010) | Kept a number of instances of a role running | No figure; [retired in 2024][azureretire] | The instance count, rolling upgrades | Windows guests and Azure only |
| [CloudFormation][cfn] (2011), [Heat][heat] (2013) | Created resources from a template, in the right order | No figure for either | A declarative template | They act when we update the stack |
| [Mesos][mesos] (2009), [Marathon][marathon] | Shared a cluster among frameworks | [In the Attic][attic] since 2025 | Two-level scheduling at tens of thousands of nodes | Needed a framework and ZooKeeper to be useful |
| [Docker Swarm][swarm] (2014) | A scheduler built into Docker | 21% in the [2018 CNCF survey][cncf18]; no recent figure | Nothing extra to install | A small feature set we couldn’t extend |
| [Nomad][nomad] (2015) | One binary that schedules containers, JVMs and VMs | No figure; part of [IBM][ibm] since 2025 | Simplicity, tasks that aren’t containers | A small ecosystem, a single vendor |
| [Kubernetes][k8s] (2014) | Reconciles declared objects, and lets us add our own | 82% of container users ([2025 survey][cncf25]) | One extensible API for everything | Many independent loops, a lot to learn |
| [KEDA][keda] (2019) | Scales a workload on external events, down to zero | 22% in production ([2025 survey][cncf25projects]) | Reuses the HPA | Can’t choose which replica goes away |
| [Karpenter][karpenter] (2021) | Launches machines that fit the pending pods | About 34% of nodes ([Datadog’s customers][datadog]) | No node groups to define | Uneven support outside AWS and Azure |
| [Cilium][ciliumgrad] | Pod networking and policy with eBPF | 60% of 232 respondents ([vendor survey][isovalent]) | Rules by name and by HTTP request | Rules by name depend on its own DNS proxy |
| [KubeVirt][kubevirt] (2016) | Runs VMs as Kubernetes resources | 26% of Kubernetes users in production ([a survey cited at graduation][graduation]) | One control plane for VMs and containers | Storage and VM conversion take work |
| [Agent Substrate][substrate] (2026) | Maps many agents onto a pool of worker pods | Two named users ([Google, December 2026][benchmark]) | Suspends idle agents, resumes them fast | Kubernetes tools see workers, not agents |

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
[architecture]: https://github.com/agent-substrate/substrate/blob/main/docs/concepts/architecture.md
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
[cnicncf]: https://www.cncf.io/projects/container-network-interface-cni/
[virtualips]: https://kubernetes.io/docs/reference/networking/virtual-ips/
[nft]: https://kubernetes.io/blog/2025/02/28/nftables-kube-proxy/
[ipvs]: https://kubernetes.io/blog/2026/11/16/ipvs-removal/
[kpr]: https://docs.cilium.io/en/stable/network/kubernetes/kubeproxy-free/
[secgroups]: https://docs.openstack.org/neutron/latest/admin/intro-os-networking.html
[k17]: https://kubernetes.io/blog/2017/06/kubernetes-1-7-security-hardening-stateful-application-extensibility-updates/
[netpol]: https://kubernetes.io/docs/concepts/services-networking/network-policies/
[flannel]: https://github.com/flannel-io/flannel/blob/master/README.md
[fqdn]: https://docs.cilium.io/en/stable/security/dns/
[cnp]: https://network-policy-api.sigs.k8s.io/api-overview/
[ciliumgrad]: https://www.cncf.io/announcements/2023/10/11/cloud-native-computing-foundation-announces-cilium-graduation/
[dpv2]: https://docs.cloud.google.com/kubernetes-engine/docs/concepts/dataplane-v2
[azurecilium]: https://learn.microsoft.com/en-us/azure/aks/azure-cni-powered-by-cilium
[vpccni]: https://docs.aws.amazon.com/eks/latest/best-practices/vpc-cni.html
[isovalent]: https://cloudnativenow.com/features/survey-surfaces-myriad-kubernetes-networking-challenges/
[ingress119]: https://kubernetes.io/blog/2020/08/26/kubernetes-release-1.19-accentuate-the-paw-sitive/
[gwapi]: https://kubernetes.io/blog/2023/10/31/gateway-api-ga/
[ingressnginx]: https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/
[sandboxnet]: https://github.com/kubernetes-sigs/agent-sandbox/blob/main/extensions/api/v1beta1/sandboxtemplate_types.go
[substratedocs]: https://docs.cloud.google.com/kubernetes-engine/ai-ml/about-agent-substrate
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
[opswarefiling]: https://www.sec.gov/Archives/edgar/data/0001100813/000104746907005796/a2178938zscto-c.htm
[vsphere]: https://www.vmware.com/products/cloud-infrastructure/vsphere
[vmwarecustomers]: https://www.ciodive.com/news/broadcom-vmware-vcf-adoption-second-phase/759406/
[azureretire]: https://learn.microsoft.com/en-us/lifecycle/products/azure-cloud-services-classic
[cncf18]: https://www.cncf.io/blog/2018/08/29/cncf-survey-use-of-cloud-native-technologies-in-production-has-grown-over-200-percent/
[nomad]: https://developer.hashicorp.com/nomad
[k8s]: https://kubernetes.io
[ibm]: https://newsroom.ibm.com/2025-02-27-ibm-completes-acquisition-of-hashicorp,-creates-comprehensive,-end-to-end-hybrid-cloud-platform
