# Create a new service
There are X steps to add a new service in the API.

A hello world example is available in the git branch documentation/add_a_new_service

## Add the protobuf file
Your protobuf file must to be in the folder protos, for the example the file is helloworld.proto

```
syntax = "proto3";

package example;

service HelloWorldService {
    rpc SayHello (InitTransactionRequest) returns (FitnessResponse) {}
}

message HelloRequest {
    string message = 1;
}

message HelloResponse {
    string message = 2;
}

```