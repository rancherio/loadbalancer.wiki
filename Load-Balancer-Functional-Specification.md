Overview
----------
This doc is to keep track of the development process/stages for the Rancher Load Balancer feature

Major dev stages
----------------
1. Create DB and API targets (including API Authentication and Target State Transitioning) 
2. Attach Process logic to each State Transition
3. HA proxy Agent instance deployment
* deploy the HA proxy container
* expose its public port to the host so it can listen to the Cattle Server events and receive the configuration updates
4. Hook in the Configuration Item Framework in order to 