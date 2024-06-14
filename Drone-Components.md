# Drone Builds
## [Drone Build One](Drone-Build-One)
### Design Decisions
* 250mm drone frame with 5" propellers
* Flight time of at least 10 minutes
### Metrics
* Estimated Price: $1,788
* Total Weight: 743g (3d printed 1,130g)
* Hover Flight time: 3.4 minutes
### Considerations


## [Drone Build Two](Drone-Build-Two)
### Design Decisions
* 300mm drone for components spacing
* 6" 2 bladed propellers and 1,500KV motors for more efficient flight
* Switch to Jetson Nano compute board for reduction of cost during development (drop in NX when more compute power is needed)
### Metrics
* Estimate Price: $1,018
* Total Weight: 631g (931g 3d printed)
* Hover Flight Time: 7.7 minutes
### Considerations
* Drone body design is very important for the flight time. Upper limit of drone body weight is 500g, but we should aim for 350g.


## [Drone Build Three](Drone-Build-Three)
### Design Decisions
* Move to a Raspberry Pi 5 8Gb for significant cost reduction (ability to extend to Orin NX in 6 months)
* Move to 1550 mAh battery for improved flight time
### Metrics
* Estimated Price Per Drone: $719
* Total Weight: 576g (876g with printed body)
* Hover Flight Time: 11.8 minutes (200g body weight) and 5.9 minutes (500g body weight)
### Considerations
* Moving to a Pi enables the building of two drones and the reduction of cost of crashes. When we are ready, we will upgrade to the Orin NX