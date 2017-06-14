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

To compile your protobuf file, update the file CMakeLists.txt : 
 - after line 31 section add the new protobuf file in a variable: 

``` set(PROTO_FILE_HELLO ${CMAKE_CURRENT_SOURCE_DIR}/protos/helloworld.proto) ```

 - at line 34 and 35 add your file variable at the end of the functions protobuf_generate_cpp and grpc_generate_cpp: 

```
protobuf_generate_cpp(PROTO_SRCS PROTO_HDRS ${PROTO_SRC_DIR} ${PROTO_FILE_HCFI} ${PROTO_FILE_HELLO})
grpc_generate_cpp(GRPC_SRCS GRPC_HDRS ${PROTO_SRC_DIR} ${PROTO_FILE_HCFI} ${PROTO_FILE_HELLO})
```