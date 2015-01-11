Overview
----------
This doc is to keep track of the development process/stages for the Rancher Load Balancer feature

Dictionary
-----------
**lb-instance** - the instance container where HA proxy software is installed
**Agent** - the server (container) where rancher-agent code is deployed

Major dev stages
----------------
1. Create DB and API targets (including API Authentication, Api Actions and Object States Transitions) 
2. Attach Process logic to each State Transition
3. HA proxy Agent instance deployment, cattle server logic

* add HA proxy software to the Image (the same image will be shared by rancher-agent, network-instance and haProxy-instance)
* HA proxy container deployment logic (on LB creation)

4. Hook in the Configuration Item Framework: used to generate and pass the config updates to the backend (HA proxy container)
5. Generate valid configuration based on the LB container(s)/target(s) DB records
6. HA proxy Agent instance deployment, rancher-agent logic
* start HA proxy software on the haProxy instance
* expose public port to the host so it can listen to the Cattle Server events and receive the configuration updates
7. Config & Restart HA proxy.
8. External Handler development. The handler will be used to send commands to Route 53. 
* should be written in Go
* will be the only piece of code placed under rancherio/loadbalancer project
* might need to expose API credentials of Route53 on cattle server and expose it to the handler via configuration API request.

#1 - should be done first so the UI development can be started right away
#2-#4 - cattle server code only, will be tested on simulator first
#5-#7 - lb-instance backend development.