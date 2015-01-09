Overview
--------
This doc covers high level design and V1 feature set for Rancher Load Balancer Service

References
----------
[Feature: Load Balancer Service](https://github.com/rancherio/rancher/issues/28)

Use cases
-----------

API Targets
----------
1) /**globalloadbalancer** (extends loadbalancer)

2) /**loadbalancer**

Request fields:
* name (String, required)
* hostIds (Set of Long, required) - accepts only single value


Response fields:
* all the request fields
* id
* manage (boolean, determines if the user can perform actions on the object)
* loadbalancerloadbalancertargetmaps
* loadbalancerloadbalancerlistenermaps
* loadbalancerloadbalancerpolicymaps

Operations:
* CRUD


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
* CRUD

Amazon behavior: listener can't exist w/o the load balancer.


4) /**loadbalancerpolicy**

Request fields:
* loadBalancerId (Long, required)
* name (String, required)
* type (All available policy types will be listed when call /loadbalancerpolicytype)
* attributes (Map, required)

Response fields:
* all the request fields
* id

Operations:
* CRUD


Amazon behavior: policy can't exist w/o the load balancer.


5) /**loadbalancertarget**

Request fields:
* instanceId (Long, optional)
* ipAddress (String, optional)

Response fields:
* all the request fields
* id

Operations:
* addToLoadBalancer - as a result, loadbalancerloadbalancerlistenermap entry (#7) is generated
* removeFromLoadBalancer - as a result, the entry from loadbalancerloadbalancerlistenermap (#7) is removed


6) /**loadbalancerloadbalancerlistenermaps**

Fields:
* lbId
* instanceId

7) /**loadbalancerloadbalancertargetmaps**

Fields:
* lbId
* targetId

8) /**loadbalancerloadbalancerpolicymaps**

Fields:
* lbId
* policyId

9) /**loadbalancerpolicytype**

Returns list of supported policies types (TBD based on what haProxy/Route 53 support)

TBD in future versions
----------
* Add SSL Certificate support
* HA proxy containers load management