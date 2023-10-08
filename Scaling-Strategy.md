## Overview
This document outlines a scaling strategy for the PrimeNumber Verification service.

## Current Architecture
The service processes messages from a gRPC endpoint and posts both messages and results to the internal message bus. Another process, the Monitor, processes these messages and prints them to the console.
![Current Architecture](https://github.com/MikeDenisov/PrimeNumberVerification/assets/2705064/4251a26f-ff60-4ba3-a71c-36ad7619c260)

## Scaling up
To achieve scalability for hundreds of servers, from the application perspective, I'll consider following modifications:
* Create docker image, and put configuration in environment variables.
* Add Monitoring Strategy to publish service instance state to external monitoring system. This will enable to monitor and heath-check all instances from one place.
### Monitor modification options
**Option 1:** By switching the Output Strategy to utilize a distributed Pub/Sub Event Stream, we can connect all servers to a single monitoring service and consume aggregated service statistics at predefined intervals.

<img src="https://github.com/MikeDenisov/PrimeNumberVerification/assets/2705064/d9455a5f-082c-428e-bb17-bdd6ad1e3c8d" width="600">

**Option 2:** Alternatively, we can segregate the Monitor Module into a distinct service responsible for processing messages from a set of servers. While this simplifies the service itself and makes modifications to the monitoring system more straightforward, it may result in a substantial increase in internal traffic and the potential for the Event Stream to become a bottleneck.

<img src="https://github.com/MikeDenisov/PrimeNumberVerification/assets/2705064/b358b522-55f7-4e95-92de-07242f48e64a" width="600">

### High-scale design overview
From a holistic system perspective, our solution is engineered to efficiently handle high-scale traffic. To achieve this, we could employ following strategies:

* Load Balancer Distribution
We can leverage a load balancer to evenly distribute incoming requests across multiple server instances. This load balancing mechanism ensures optimal resource utilization and high availability.

* Health-Checking with Monitor Data
To ensure the health and readiness of our servers, we can utilize data from the Monitor module. This data serves as a crucial input for health checks, allowing us to dynamically route traffic away from unhealthy instances and maintain system stability.

* Request Caching at Load Balancer
An additional option is caching requests directly at the load balancer. Caching frequently requested responses at the edge of the network, can significantly reduce the load on the servers and improve response times.

<img src="https://github.com/MikeDenisov/PrimeNumberVerification/assets/2705064/5d1c7850-1934-4cf9-aa7c-f7eb6102e9ad" width="700">

### Further Thoughts
While the calculation of prime numbers is currently efficient and can be performed and cached on each server at startup, it's important to consider the potential challenges when dealing with very large numbers. As we contemplate increasing the limit for prime number calculations, we may encounter performance issues and resource constraints.

In such scenarios, it becomes advantageous to maintain a repository of known prime numbers in a dedicated storage solution. This storage can serve as a valuable resource for the service, especially during startup, as it eliminates the need for recalculating known primes repeatedly.

To achieve this, it would be reasonable to introduce a separate worker component responsible for calculating and updating the repository with new prime numbers. This worker can continuously generate and store primes in the storage, ensuring that the service has access to an up-to-date and extensive list of prime numbers when needed.

<img src="https://github.com/MikeDenisov/PrimeNumberVerification/assets/2705064/fcd9a6b7-4a90-476b-9237-a47d4808de8d" width="900">
