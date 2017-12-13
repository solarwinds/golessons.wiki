This workshop provides a simple introduction to some of the key concepts in Go and shows how to produce a simple example of a real-world use case. However, there are many things we weren't able to cover in the time provided. What follows is a list of the next things you should learn to continue to round out your Go knowledge.

### Interfaces
[Go interfaces](https://gobyexample.com/interfaces) are implicit. If a type has methods that match those (in name and signature) defined in an interface, than by definition, it satisfies that interface. In much of the Go code you read, you’ll see functions and methods taking *interfaces* as arguments instead of concrete types. This is for much the same reason as in other languages — it’s useful to define multiple things that implement the same interface and then manipulate those things with dependency injection for the purposes of integration testing etc.

### Embedding
The Effective Go document has a [good explanation of embedding](https://golang.org/doc/effective_go.html#embedding) for both structs and interfaces.


#### Structs
It’s possible to get a lightweight semi-approximation of inheritance by embedding one struct inside another. When a Foo is embedded in the definition of Bar, all of the methods defined on Foo are also available on a Bar:

```go
package main

import "fmt"

type Foo struct {
	Name string
}

type Bar struct {
	*Foo
}

func (f *Foo) PrintHello() {
	fmt.Println("Hello")
}

func main() {
	bar := &Bar{}
	bar.PrintHello()
}
```

#### Interfaces
It’s possible to embed an interface in a struct, and one practical advantage that this allows is that that struct can satisfy the interface while only implementing a subset of the methods defined in the interface. This is useful when you know that your type will only need to use a subset of the interface and you don’t want to have to define a bunch of no-op methods. It's possible to also use this technique to define *new* interfaces that represent the union of two pieces of functionality. From Effective Go:

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Writer interface {
    Write(p []byte) (n int, err error)
}

// ReadWriter is the interface that combines the Reader and Writer interfaces.
type ReadWriter interface {
    Reader
    Writer
}
```

### gRPC
While not a part of Go per se, [gRPC](https://grpc.io) is an extremely important in the Go ecosystem, providing a sophisticated communications channel based on http2. It uses Protobufs for message and service definitions, meaning that it provides for auto-generated clients in a wide variety of languages. Many of the APIs in the cloud-native world (containerd, etcd, and others) are predicated on gRPC, as is the Snap telemetry framework that AppOptics’ agent is based on.

### Contexts
Go is frequently used to implement micro services and RPC servers. It should therefore not be surprising that the standard library provides a mechanism for propagating information across service boundaries in order to enforce global timeouts, carry arbitrary contextual information from service to service, etc. The [context package](https://golang.org/pkg/context/) implements this functionality in Go. If you know C#'s `ExecutionContext` class, the concepts here should be familiar.
