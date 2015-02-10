Overview
--------
This doc covers high level design and V1 feature set for Rancher Load Balancer Service

References
----------
[Feature: Load Balancer Service](https://github.com/rancherio/rancher/issues/28)

Dictionary
----------
**GLB** - Global Load Balancer (Route53)

**LB** - Load Balancer created and managed by Rancher. Gets backed up by (n) number of HA proxy containers started on the hosts registered for this LB.

**LB Listener** - a process that will listen for connection requests. It's configured with a protocol and a port number for source (client to LB) and target (LB to container) connections.

**LB Config** - Set of LB listeners, LB Health Check and Policy. 

**LB Target** - Rancher container, or user defined ip address, registered within an LB.


Use cases
-----------
**Use Case #1** User creates an LB, then add (n) number of hosts to it. Depending on number of hosts assigned the LB, the same number of HA proxy instances are launched on the backend - that enabled support for horizontal scaling. Each LB gets assigned with an LB config - set of load balancer listeners, healthchecks and policy. The LB config's listeners will apply to all the LB targets (containers or ipAddresses) assigned to the LB, on all HA proxy instances within the LB. All the above allows traffic distribution across containers within Rancher network.

**Use Case #2** User creates a GLB and (n) number of LBs. Then each LB should be registered on the GLB along with weight specified. This way traffic coming to GLB public ip, gets distributed across LBs cross clouds/zones/regions.

User flow
-----------
The user flow is defined from UseCase#1 perspective. The only extra that needs to be done for UseCase#2 - register the LB(s) on GLB

1) Create a Load Balancer Config with HealthCheck and Policy specified using **loadBalancer.create** API

**TODO**: as certificates are not supported in V1, find out what policy types can work w/o SSL

2) Create LB listener(s) using **loadBalancerListener.create** API and assign them to the LB by performing AddListener API on an LB object

**IMP**: only http/tcp protocols are supported in V1 as there is no Certificate support

3) Assign host(s) to the LB using **AddLoadHost** API on an LB object. On each of these hosts HA proxy instance gets started.

Order of steps 2 and 3 can be swapped

4) Add targets to the LB (rancher containers' IDs, or simply specify the IPs) to the LB by executing AddTarget API on a LB object. 

5) Modifying existing LB

* Listeners can be assigned/removed to/from LB Config through its lifecycle by performing Add/RemoveListener command.
* The same listener can be assigned to multiple LB Configs. So it would be enough to create one listener for 80:80:http and re-use it across configs.
* The same config can be assigned to multiple LBs. This way you can share config between 2 LBs performing the same task but in different regions for example.
* Hosts/targets can be assigned/removed to/from LB through its lifecycle by performing Add/RemoveTarget and Add/RemoveHost commands.

 
API Targets, Fields (* - required) and Actions
----------
1) /**globalLoadBalancer** 

Fields:
* globalLoadBalancerHealthCheck
* globalLoadBalancerPolicy

Actions:
* CRUD
* addLoadBalancer/removeLoadBalancer


2) /**loadBalancer**

Fields:
* loadBalancerConfigId (*)
* globalLoadBalancerId 
* weight

Actions:
* CRUD
* add/removeTarget
* setTargets
* add/removeHost


3) /**loadBalancerListener**

Fields:
* srcPort (*)
* sourceProtocol (*)
* targetPort
* targetProtocol

Actions:
* CRUD

4)  /**loadBalancerConfigs**
* loadBalancerHealthCheck
* loadBalancerPolicy

Actions:
* CRUD
* add/removeListener
* setListeners

5) /**loadBalancerConfigListenerMaps**

Fields:
* loadBalancerConfig
* loadBalancerListener

Actions: 
* None

CRUD actions are not available here. Mapping gets created/removed by performing add/removeListener, setListeners on an LB Config object

5) /**loadBalancerTargets**

* loadBalancerId 
* instanceId (mutually exclusive with ipAddress)
* ipAddress (mutually exclusive with instanceId)

Actions: 
* None

CRUD actions are not available here. Mapping get created/removed by performing add/removeTarget on a LB object

6) /**loadBalancerHostMaps** 

* loadBalancerId
* hostId

Actions: 

* None

CRUD actions are not available here. Mapping get created/removed by performing add/removeHost, setHosts on a LB object



Full Functional spec
-----------
[LB functional spec](https://github.com/rancherio/loadbalancer/wiki/Load-Balancer-Functional-Specification)

TBD in future versions
----------
* Add SSL Certificate support
* Implement Start/Stop actions for the LB. Those actions are meant to reload HA proxy config and do HA proxy restart if something goes wrong.
* Add LB autoscale