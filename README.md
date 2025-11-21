# rpc
Remote procedure call sample and integration
# Question
please introduce me RPC samples in English.
# Answare be ChatGPT
Below are **clean, minimal RPC examples in English** for Linux.
I provide:

1. **ONC/Sun RPC using rpcgen** (built into Linux)
2. **gRPC (C++)** (modern industry standard)

You can copy-paste and run them directly.

# ✅ 1. Minimal ONC RPC (SunRPC / rpcgen) Example

This example uses the classic Linux `rpcgen` tool.

## **(A) Interface Definition — `calc.x`**

```c
/* calc.x : RPC interface definition */
program CALC_PROG {
    version CALC_VERS {
        int ADD(int, int) = 1;
    } = 1;
} = 0x31234567;
```

## **(B) Generate RPC code**

```
$ rpcgen calc.x
```

This produces:

```
calc.h
calc_clnt.c
calc_svc.c
calc_xdr.c
```

## **(C) Server Implementation — `calc_server.c`**

```c
#include "calc.h"

int *add_1_svc(int a, int b, struct svc_req *req) {
    static int result;
    result = a + b;
    return &result;
}

int main() {
    SVCXPRT *transp;

    pmap_unset(CALC_PROG, CALC_VERS);

    transp = svcudp_create(RPC_ANYSOCK);
    svc_register(transp, CALC_PROG, CALC_VERS, calc_prog_1, IPPROTO_UDP);

    transp = svctcp_create(RPC_ANYSOCK, 0, 0);
    svc_register(transp, CALC_PROG, CALC_VERS, calc_prog_1, IPPROTO_TCP);

    svc_run(); // never returns
    return 0;
}
```

## **(D) Client Implementation — `calc_client.c`**

```c
#include "calc.h"
#include <stdio.h>

int main(int argc, char *argv[]) {
    if (argc != 4) {
        printf("usage: %s <server> <a> <b>\n", argv[0]);
        return 1;
    }

    CLIENT *cl = clnt_create(argv[1], CALC_PROG, CALC_VERS, "tcp");
    if (cl == NULL) {
        clnt_pcreateerror(argv[1]);
        return 1;
    }

    int a = atoi(argv[2]);
    int b = atoi(argv[3]);
    int *result = add_1(a, b, cl);

    if (result == NULL) {
        clnt_perror(cl, "add_1 call failed");
        return 1;
    }

    printf("Result = %d\n", *result);
    clnt_destroy(cl);
    return 0;
}
```

## **(E) Compile & Run**

```
$ gcc -o calc_server calc_server.c calc_svc.c calc_xdr.c -lnsl
$ gcc -o calc_client calc_client.c calc_clnt.c calc_xdr.c -lnsl

# Terminal 1
$ ./calc_server

# Terminal 2
$ ./calc_client localhost 10 20
Result = 30
```

# ✅ 2. Minimal gRPC (C++) Example

A more modern RPC widely used in production systems.

---

## **(A) Proto Definition — `calc.proto`**

```proto
syntax = "proto3";

service Calculator {
  rpc Add (AddRequest) returns (AddReply);
}

message AddRequest {
  int32 a = 1;
  int32 b = 2;
}

message AddReply {
  int32 result = 1;
}
```

## **(B) Generate C++ Code**

```
$ protoc --cpp_out=. --grpc_out=. \
  --plugin=protoc-gen-grpc=`which grpc_cpp_plugin` calc.proto
```

—

## **(C) Server — `calc_server.cc`**

```cpp
#include "calc.grpc.pb.h"
#include <grpcpp/grpcpp.h>

class CalculatorServiceImpl final : public Calculator::Service {
  grpc::Status Add(grpc::ServerContext*,
                   const AddRequest* request,
                   AddReply* reply) override {
    reply->set_result(request->a() + request->b());
    return grpc::Status::OK;
  }
};

int main() {
  CalculatorServiceImpl service;

  grpc::ServerBuilder builder;
  builder.AddListeningPort("0.0.0.0:50051",
      grpc::InsecureServerCredentials());
  builder.RegisterService(&service);

  std::unique_ptr<grpc::Server> server(builder.BuildAndStart());
  server->Wait();
}
```
## **(D) Client — `calc_client.cc`**

```cpp
#include "calc.grpc.pb.h"
#include <grpcpp/grpcpp.h>
#include <iostream>

int main() {
  auto channel = grpc::CreateChannel(
      "localhost:50051", grpc::InsecureChannelCredentials());

  std::unique_ptr<Calculator::Stub> stub =
      Calculator::NewStub(channel);

  AddRequest req;
  req.set_a(10);
  req.set_b(20);

  AddReply rep;
  grpc::ClientContext ctx;

  grpc::Status status = stub->Add(&ctx, req, &rep);

  if (status.ok()) {
    std::cout << "Result = " << rep.result() << std::endl;
  } else {
    std::cerr << "RPC failed\n";
  }
}
```
## **(E) CMake Example**

```cmake
cmake_minimum_required(VERSION 3.5)
project(calc)

find_package(gRPC REQUIRED)
find_package(Protobuf REQUIRED)

add_executable(server calc_server.cc calc.pb.cc calc.grpc.pb.cc)
target_link_libraries(server gRPC::grpc++ protobuf::libprotobuf)

add_executable(client calc_client.cc calc.pb.cc calc.grpc.pb.cc)
target_link_libraries(client gRPC::grpc++ protobuf::libprotobuf)
```

# If you want, I can also provide:

✅ Python gRPC sample
✅ Go or Rust RPC samples
✅ D-Bus RPC example for Linux desktop
✅ JSON-RPC or XML-RPC example
✅ Automotive RPC patterns (AUTOSAR CDD / RTE / SOME/IP)

Would you like more RPC examples in another language or environment?
