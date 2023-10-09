# Development Process

## Plan
With a timeline of 5 days, I structured my work into the following steps:

1. Repository setup. Setting up the application scaffold, including client and server projects, with basic communication. Makefile, to streamline future testing.
2. Server implementation.
3. Client implementation.
4. Bringing all components together, testing, polishing, etc.
5. Documentation.

Following this plan, I began each day by developing the MVP for the planned module and then iteratively improved it within the day's timeframe.

## Server
During the design of the server-side component, I considered potential bottlenecks that could impact its performance. My candidates for bottlenecks were as follows:

### Algorithm
To address the potential bottleneck related to the prime number calculation algorithm, I researched and found that the best-performing algorithm provided O(n / log(log(n))) performance. Given that the service had a predefined number limit, I decided to precalculate and serve these values with O(1) time complexity using a HashMap.

### Monitoring
The server needed to maintain summarized statistics based on every received message. Since the gRPC service code was executed from multiple threads, I chose to pass the message and result to a MessageBus to release the service thread as soon as possible. I had considered using a simple concurrent queue, which could have also worked, but I opted for a local in-memory MessageBus. This choice allows for potential future extensions, such as switching to a distributed MessageBus for collecting more detailed statistics from services, simply by changing the configuration. It also may serve for testing purposes.

On the other hand, the message handler aggregates messages in the statistics storage for monitoring purposes. The monitor background worker is executed with a specified delay (1 second) and calls the output module.

### Output
The output logic is abstracted using the Strategy pattern, providing an extensibility point for future enhancements. If we need to send statistics in a way other than the console, we can easily implement it without modifying the Monitor itself.

## Client
The primary performance goal for the client was to execute as many simultaneous service requests as possible at a certain rate, even if the output might be slow due to console printing. I designed the client with the following structure:

- [Requests Executor Worker] -> [Rate Limiter] -> gRPC Client (execution pipeline)
- [Requests Executor Worker] -result-> [Concurrent Queue] <- [Results Processor] -> [Console] (execution results processing and output)

### Requests Executor Worker
Given the total number of requests, it executes the gRPC client and response validation logic using ThreadPool, limited by the Rate Limiter to produce requests at a specified rate. After validation, it places raw results into a concurrent queue to ensure quick thread release.

### Rate Limiter
The Rate Limiter encapsulates logic that ensures the required rate of requests. I implemented a fixed-window approach, which generates bursts of requests with possible pauses at the end of the time slot, but it could be easily replaced with a different implementation if needed.

### Results Processor Worker
This worker processes requests, retrieves results from the queue, and works in a single thread. It updates the collected statistics and prints it using the console.

## Conclusion
I'm not sure what else to add to this document, except that it was an interesting and enjoyable task.

Thank you for assigning it. I really enjoyed working on it! :)
