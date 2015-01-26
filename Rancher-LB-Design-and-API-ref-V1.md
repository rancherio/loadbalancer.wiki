Overview
--------
This doc covers high level design and V1 feature set for Rancher Load Balancer Service

References
----------
[Feature: Load Balancer Service](https://github.com/rancherio/rancher/issues/28)

Dictionary
----------
**GLB** - Global Load Balancer (Route53)

**LB** - Load Balancer created and managed by Rancher. 

**LB Config** - 

**LB Listener**

**LB Target**


Use cases
-----------
**Use Case #1** User creates an LB, then add (n) number of hosts to it. Depending on number of hosts assigned the LB, the same number of HA proxy instances are launched on the backend - thats the way t horizontal scaling. Each LB gets assigned with an LB config - set of load balancer listeners, healthchecks and policy. The LB config will apply to all the LB targets (containers or ipAddresses) assigned to the LB, on all HA proxy instances within the LB. All the above allows traffic distribution across containers within Rancher network.

**Use Case #2** User creates a GLB and (n) number of LBs. Then each LB should be registered on the GLB along with weight specified. This way traffic coming to GLB public ip, gets distributed across LBs cross clouds/zones/regions.

User flow
-----------
The user flow is defined from UseCase#2 perspective. GLB flow will re-use the same logic

1) Create an LB for the host(s); specify policy and a healthcheck. Optionally specify target(s) (you can add/modify it later).

**TODO**: as certificates are not supported in V1, find out what policy types can work w/o SSL

2) Create an LB listener(s).

**IMP**: only http/tcp protocols are supported in V1 as there is no Certificate support

3) Assign the LB listener(s) to the LB by performing AddLoadBalancerListener on a LB object

4) Add targets to the LB (rancher containers' IDs, or simply specify the IPs) to the LB by executing AddLoadBalancerTarget Action on a LB object. All listeners assigned to the LB, will be applied to all the targets within the LB.

5) Modifying existing LB

* Listeners/targets can be assigned/removed to/from LB through its lifecycle by performing Add/RemoveLoadBalancerListener and Add/RemoveLoadBalancerTargets commands
* The same listener can be assigned to multiple LBs. So it would be enough to create one listener for 80:80:http and re-use it across multiple LBs.
* TBD: we probably shouldn't allow removing LB listener if its referenced by LBs. It has to be removed from the LBs first.
 
API Targets and Actions
----------
1) /**globalloadbalancer** (extends loadbalancer)

Request fields:
* hostIds (Array[Host], required)

2) /**loadbalancer**

Fields:
* name (String, required)
* hostId (Host, required) - this value will be hidden from the GLB as that one accepts an Array of HostIds
* healthcheck (optional)
* loadbalancertargets (optional)
* loadbalancerpolicies (optional)
* managed (boolean, true if lb is created by the user, false - if created by GLB code. Not exposed in the request, set internally)


Actions:
* CRUD
* Add/RemoveLoadBalancerListener - performed on a single pre-created listener object
* SetLoadBalancerListeners - performed on a set of listeners. You can select/unselect multiple ones here.
* Add/RemoveLoadBalancerTarget - a single LB target (ipAddress/instanceId) will be createdAndAdded/removed here.
* SetLoadBalancerTargets - Multiple targets (IpAddresses/instanceIds) can be createdAndAdded/removed as a part of this operation. 


3) /**loadbalancerlistener**

Fields:
* srcPort (int, required)
* targetPort (int, required)
* sourceProtocol (String, required)
* targetProtocol (String, required)
* loadBalancerId (Long, required)


Actions:
* CRD (no updates are supported; if changes are needed, old listener should be removed, and new created)


4) /**loadbalancerloadbalancerlistenermaps**

Fields:
* lbId (LoadBalancer ref)
* lbListenerId (LoadBalancerListener ref)

Actions: 

* R

CD are not available here. Mapping gets created/removed by performing Add/Set/RemoveLoadBalancerListener on a LoadBalancer object

5) /**loadbalancerloadbalancertargets** - targets assigned to the LB, are kept in the same "cattle.target" db, this API schema will contain links to the both types

* lbId
* instanceId
* ipAddress

Actions: 

* R

CD are not available here. Mapping gets created/removed by performing Add/Remove/SetLoadBalancerTarget 

6) TBD - host mapping table



Full Functional spec
-----------
[LB functional spec](https://github.com/rancherio/loadbalancer/wiki/Load-Balancer-Functional-Specification)

TBD in future versions
----------
* Add SSL Certificate support
* Implement Start/Stop actions for the LB. Those actions are meant to reload HA proxy config and do HA proxy restart if something goes wrong.