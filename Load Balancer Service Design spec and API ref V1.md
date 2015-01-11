Overview
--------
This doc covers high level design and V1 feature set for Rancher Load Balancer Service

References
----------
[Feature: Load Balancer Service](https://github.com/rancherio/rancher/issues/28)

Dictionary
----------
**GLB** - Global Load Balancer (Route53)

**LB** - Local Load Balancer - the HA proxy container instance Rancher creates on per host basis

**LB-instance** - the instance container where HA proxy software is installed

Use cases
-----------
**Use Case #1** User creates an LB to manage his instances on a particular host. This LB will be treated as a local LB, and can't be assigned to GLB

**Use Case #2** User creates a GLB to manage instances on multiple hosts. LB(s) creation is triggered automatically on every host specified. One LB per host is spanned. 

User flow
-----------
The user flow is defined from UseCase#2 perspective. GLB flow will re-use the same logic

1) Create an LB for the host(s); specify policy and a healthcheck. Optionally specify target(s) (you can add/modify it later).

**TODO**: as certificates are not supported in V1, find out what policy types can work w/o SSL

2) Create an LB listener(s).

**IMP**: only http/tcp protocols are supported in V1 as there is no Certificate support

3) Assign the LB listener(s) to the LB by performing AddLoadBalancerListener on a LB object

4) Add instances to the LB (rancher containers' IDs, or simply specify the IPs) to the LB by executing AddInstanceToLoadBalancer Action on a LB object. All listeners assigned to the LB, will be applied to all the instances within the LB.

5) Modifying existing LB

* Listeners/targets can be assigned/removed to/from LB through its lifecycle by performing Add/RemoveLoadBalancerListener and AddInstanceToLoadBalancer/RemoveInstanceFromLoadBalancer commands
* The same listener can be assigned to multiple LBs. So it would be enough to create one listener for 80:80:http and re-use it across multiple LBs.
* TBD: we probably shouldn't allow removing LB listener if its referenced by LBs. It has to be removed from the LBs first.
 
API Targets
----------
1) /**globalloadbalancer** (extends loadbalancer)

Request fields:
* hostIds (Array[Host], required)

2) /**loadbalancer**

Fields:
* name (String, required)
* hostId (Host, required) - this value will be hidden from the GLB as that one accepts an Array of HostIds
* health (optional)
* loadbalancerinstances (optional)
* loadbalancerpolicies (optional)
* manage (boolean, true if lb is created by the user, false - if created by GLB code. Not exposed in the request, set internally)


Actions:
* CRUD
* Add/RemoveLoadBalancerListener - performed on a single pre-created listener object
* SetLoadBalancerListeners - performed on a set of listeners. You can select/unselect multiple ones here.
* AddInstanceToLoadBalancer/RemoveInstanceFromLoadBalancer - a single LB instance (ipAddress/instanceId) will be createdAndAdded/removed here.
* SetLoadBalancerInstances - Multiple instances (IpAddresses/instanceIds) can be createdAndAdded/removed as a part of this operation. 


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

5) /**loadbalancerloadbalancertargets** - as host and instances assigned to the LB, are kept in the same "cattle.target" db, this API schema will contain links to the both types

* lbId
* CreateType: Host/Instance

Actions: 

* R

CD are not available here. Mapping gets created/removed by performing AddInstanceToLoadBalancer/RemoveInstanceFromLoadBalancer/SetLoadBalancerInstances or Update operation to update the HostId(s) on an LB

6) /**loadbalancerloadbalancerinstance**, extends loadbalancerloadbalancertargets

Returns the instances assigned to a LB

Fields:
* lbId (LoadBalancer ref)
* instanceId (Container ref)
* ipAddress

7) /**loadbalancerloadbalancerhost**, extends loadbalancerloadbalancertargets

Lists the hosts assigned to a LB

Fields:
* lbId (LoadBalancer ref)
* hostId (Host ref)



New DB tables
---------------
All standard fields - id, name, state, kind, data, etc - are coming by default. I've listed only extra fields + emphasize object specific info if stored in the standard field

1) load_balancer
* hostId (null for a GLB; host mappings are stored in lb_target table for it)
* health

LBPolicy(s) info is stored in the "data" field


2) lb_target
* instance_id
* ipAddress
* host_id
* load_balancer_id
* weight (populated only when kind="host")

"kind" field can take "host"/"instance" values depending on the target type

3) lb_listener
* src_port
* srt_protocol
* target_port
* target_protocol

4) load_balancer_lb_listener_map
* lb_id
* lb_listener_id



Full Functional spec
-----------
[LB functional spec](https://github.com/rancherio/loadbalancer/wiki/Load-Balancer-Functional-Specification)

TBD in future versions
----------
* Add SSL Certificate support
* LB-instance load management (multiple LB-instances per host support, startup/shutdown on demand)
* Implement Start/Stop actions for the LB. Those actions are meant to reload HA proxy config and do HA proxy restart if something goes wrong.