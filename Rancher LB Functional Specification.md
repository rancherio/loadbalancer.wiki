Overview
----------
This doc is to keep track of the development process/stages for the Rancher Load Balancer feature

Dictionary
-----------
**LB-instance** - the instance container where HA proxy software is installed

Major dev stages
----------------
1. Create DB and API targets (including API Authentication, Api Actions and Object States Transitions) 
2. Attach Process logic to each State Transition
3. LB-instance deployment, cattle server logic
  * add HA proxy software to the Image (the same image will be shared by rancher-agent, network-instance and haProxy-instance)
  * LB-instance deployment logic
4. Hook in the Configuration Item Framework: used to generate and pass the config updates to the LB-instance
5. Generate valid configuration based on the LB listener(s)/target(s) DB records
6. LB-instance deployment, rancher-agent logic
  * start HA proxy software on the haProxy instance
  * expose public port to the host so it can listen to the Cattle Server events and receive the configuration updates
7. Config & Restart HA proxy.
8. External Handler development. The handler will be used to send commands to Route 53. 
  * should be written in Go
  * will be the only piece of code placed under rancherio/loadbalancer project
  * might need to expose API credentials of Route53 on cattle server and expose it to the handler via configuration API request.

1 - should be done first so the UI development can be started right away

2-4 - cattle server code only, will be tested on simulator first

5-7 - LB-instance backend development.


New DB tables
----------------
All standard fields - id, name, state, kind, data, etc - are coming by default. I've listed only extra fields + emphasize object specific info if stored in the standard field

1. load_balancer
  * hostId (null for a GLB; host mappings are stored in lb_target table for it)
  * healthCheck(s) - info is stored in the "data" field
  * LBPolicy(s) - info is stored in the "data" field
2. load_balancer_target_map
  * instance_id
  * ipAddress
  * load_balancer_id
  * weight (populated only when kind="host")
3. load_balancer_listener
  * src_port
  * srt_protocol
  * target_port
  * target_protocol
4. load_balancer_lb_listener_map
  * lb_id
  * lb_listener_id
5. load_balancer_lb_host_map
TBD