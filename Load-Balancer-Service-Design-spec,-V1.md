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
* loadbalancerloadbalancerlistenermaps
* loadbalancertargets
* loadbalancerpolicies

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

4) /**loadbalancerloadbalancerlistenermaps**

Fields:
* lbId
* instanceId


New data types
1) /**loadbalancerpolicy**

Properties:
* name (String, required)
* type (Enum, required)
* attributes (Map, required)


Amazon behavior: policy can't exist w/o the load balancer.


2) /**loadbalancertarget**

Properties:
* instanceId (Long, optional)
* ipAddress (String, optional)


9) /**loadbalancerpolicytype**

How to represent enum in the API?

TBD in future versions
----------
* Add SSL Certificate support
* HA proxy containers load management