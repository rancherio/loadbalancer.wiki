Overview
--------
This doc covers high level design and V1 feature set for Rancher Load Balancer Service

References
----------
[Feature: Load Balancer Service](https://github.com/rancherio/rancher/issues/28)

Use cases
-----------

User flow
-----------



API Targets
----------
1) /**globalloadbalancer** (extends loadbalancer)

2) /**loadbalancer**

Request fields:
* name (String, required)
* hostIds (Set of Long, required) - accepts only single value
* loadbalancertargets (optional)
* loadbalancerpolicies (optional)

Response fields:
* all the request fields
* id
* manage (boolean, determines if the user can perform actions on the object)
* loadbalancerloadbalancerlistenermaps
* loadbalancertargets
* loadbalancerpolicies

Operations:
* CRUD

Create: creates an entry in the DB
Update will update all the targets and the policies.

3) /**loadbalancerlistener**

Request fields:
* srcPort (int, required)
* targetPort (int, required)
* sourceProtocol (String, required)
* targetProtocol (String, required)
* loadBalancerId (Long, required)

Response fields:
* all the request fields
* id

Operations:
* CRD
* addToLoadBalancer
* removeFromLoadBalancer

Create: just creates the entry in the DB
AddToLoadBalancer: triggers HA proxy config update. Life Cycle of the Listener? Life cycle of the Load Balancer? 

4) /**loadbalancerloadbalancerlistenermaps**

Fields:
* lbId
* instanceId

 

New DB tables
---------------
load_balancer
lb_


New data types
---------------
1) **loadbalancerpolicy**

Properties:
* name (String, required)
* type (Enum, required)
* attributes (Map, required)


2) **loadbalancertarget**

Properties:
* instanceId (Long, optional)
* ipAddress (String, optional)


2) **loadbalancerpolicytype**
* type (Enum)


Development stages
-----------

TBD in future versions
----------
* Add SSL Certificate support
* HA proxy containers load management (multiple HA proxy containers per host support)
* Implement Start/Stop actions for the load balancer