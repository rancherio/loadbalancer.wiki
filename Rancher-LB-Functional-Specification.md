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
|3|LB-instance deployment, cattle server logic|
|3.1|add HA proxy software to the Image (the same image will be shared by rancher-agent, network-instance and haProxy-instance)|
|3.2|LB-instance deployment logic|
|4|Hook in the Configuration Item Framework: used to generate and pass the config updates to the LB-instance|
|5|Generate valid configuration based on the LB listener(s)/target(s) DB records|[HA proxy config generation](https://github.com/rancherio/cattle/pull/259)
|6|LB-instance deployment, rancher-agent logic
|6.1|start HA proxy software on the haProxy instance|[Enable haproxy on agent-instance image](https://github.com/rancherio/agent-instance/pull/1)
|6.2|expose public port to the host so it can listen to the Cattle Server events and receive the configuration updates|
|7|Config & Restart HA proxy|
|8|External Handler development. The handler will be used to send commands to Route 53 should be written in Go. The handler will be the only piece of code placed under rancherio/loadbalancer project. It might need to expose API credentials of Route53 on cattle server and expose it to the handler via configuration API request|

1 - should be done first so the UI development can be started right away

2-4 - cattle server code only, will be tested on simulator first

5-7 - LB-instance backend development.
