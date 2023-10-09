# Integration Testing Plan for `PrimeNumberVerificator` gRPC Service

```
service PrimeNumberVerificator {
	rpc ValidateNumber (PrimeNumberRequest) returns (PrimeNumberReply);
}

message PrimeNumberRequest {
	int64 id = 1;
	int64 timestamp = 2;
	int64 number = 3;
}

message PrimeNumberReply {
	bool valid = 1;
}
```

## Objective
Ensure reliable functioning of the `PrimeNumberVerificator` gRPC service with a single `ValidateNumber` endpoint.

## Scope
- Validate component interactions.
- Test the functionality of the `ValidateNumber` endpoint.

## Required refactoring
- Extract service configuration to the `Startup` class to configure `WebHost` as a single configuration point for the service. This allows for easier testing by building it in the test environment. 

Alternatively `WebApplicationFactory` can be used instead.

## Environment Setup
- Create a new project for Integration tests, with a reference to the service project.
- Add a .proto file for the test client, enabling it to call the `PrimeNumberVerificator` service.
- Construct a base class for future integration tests. This class will facilitate test server setup using `Microsoft.AspNetCore.TestHost`.
- Consider implementing a test logging provider to redirect service log output into the test execution system.
- Mock the IMonitorOutputStrategy to prevent its output from being displayed in the console. This may also prove useful for testing service output.
- Utilize the test client to execute endpoints on the test-hosted service.

## Test Cases
1. **Connectivity Test:**
   - Verify successful service startup.

2. **`ValidateNumber` Endpoint Functionality:**
   - Send valid `PrimeNumberRequest`.
   - Verify `PrimeNumberReply` response.
   - Send invalid `PrimeNumberRequest`.
   - Verify error response.
