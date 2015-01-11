Overview
----------
This doc is to keep track of the development process/stages for the Rancher Load Balancer feature

Major dev stages
----------------
1. Create DB and API targets (including API Authentication and Target State Transitioning) 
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