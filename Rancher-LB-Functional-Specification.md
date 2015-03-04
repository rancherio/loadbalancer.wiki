Overview
----------
This doc is to keep track of the development process/stages for the Rancher Load Balancer feature

Dictionary
-----------
**LB-instance** - the instance container where HA proxy software is installed

Major dev stages
----------------

|Order|Task|Github commit|
---------|------|---------------|--------------------------------------------------------------------------
|1|Create DB and API targets (including API Authentication, Api Actions and Object States Transitions)|[LB schema, API and process logic](https://github.com/alena1108/cattle/commit/1d9b926eb4322456e67007116ad6bf3aa8318166)
|2|Attach Process logic to each State Transition|[LB schema, API and process logic](https://github.com/alena1108/cattle/commit/1d9b926eb4322456e67007116ad6bf3aa8318166)
|3|LB-instance deployment|-|
|3.1|add HA proxy software to the Image (the same image will be shared by rancher-agent, network-instance and haProxy-instance)|[Enable haproxy on agent-instance image](https://github.com/rancherio/agent-instance/pull/1)
|3.2|LB Instance deployment, cattle server logic|[LB Instance Deployment logic](https://github.com/rancherio/cattle/pull/213)
|4|Generate and apply haproxy.cfg based on the LB listener(s)/target(s) DB records|[HA proxy config generation](https://github.com/rancherio/cattle/pull/259)
|5|Bind listener public ports on the host (for each listener public port)| [Config update and port binding logic](https://github.com/rancherio/cattle/pull/267)
|6|Hook in the Configuration Item Framework: used to generate and pass the config updates to the LB-instance|[Config update and port binding logic](https://github.com/rancherio/cattle/pull/267)
|7|External Handler development. The handler will be used to send commands to Route 53 should be written in Go. The handler will be the only piece of code placed under rancherio/loadbalancer project. It might need to expose API credentials of Route53 on cattle server and expose it to the handler via configuration API request|

