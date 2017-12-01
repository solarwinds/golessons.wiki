## Branch guide
The code in this workshop is divided into Lessons, each of which has
several themes. The branches contain working code summarized below.

### Lesson 1

*Themes:* beginning, control of runtime behavior through flags

  * `lesson1/0-start` - prints "hello gophers" and exits
  * `lesson1/1-flags` - init sets up a bool flag, prints conditional message
  * `lesson1/2-flags-with-values` - sets up a second flag, uses in interpolated value

### Lesson 2

*Themes:* code structure, HTTP package, basic channel usage, functions as data

  * `lesson2/0-http-handler` - a new "web" package holds a web handler function
  * `lesson2/1-http-handler-extended` - inject runtime flags into handler
  * `lesson2/2-channel-for-sigint` - concurrent SIGINT handling via channel/goroutine

### Lesson 3

*Themes:* creating/using complex data types, pointers, serialization

  * `lesson3/0-using-structs` - adds a simple struct
  * `lesson3/1-struct-in-response` - serializes struct as JSON in web response
  * `lesson3/2-struct-with-methods` - adds methods and functions for dealing with the Metric struct

### Lesson 4

*Themes:* testing, mutating state, using Makefile

  * `lesson4/0-testing` - adds a test for a Metric method, Makefile has test target
  * `lesson4/1-mutating-state` - adds a method that mutates a Metric in-place
  * `lesson4/2-processing-post` - adds a handler (intentionally inefficient) for processing incoming data

### Lesson 5

*Themes:* select statement, goroutine usage, channel blocking behavior

  * `lesson5/0-async-with-bug` - adds channels for asynchronously processing metrics data, but execution blocks forever
  * `lesson5/1-async-fixed` - fix previous channel bug by creating a way for the channels to get read
  * `lesson5/2-tuneable-stop-with-bug` - adds a way to stop processing after N seconds, but has intentional channel bug
  * `lesson5/3-tuneable-stop-fixed` - fixes intentional bug by doing more in the select statement's stop handler
