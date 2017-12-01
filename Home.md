# Welcome to the golessons wiki!

## Lesson Approach
This wiki is the companion to a collection of Go code files that
implement a workshop for learning Go basics. The code files are divided
into Git branches that represent a progression of
learning, from "hello world!" to a fully fledged web server making use
of Go's concurrency features to implement asynchronous processing.


We recommend that you follow along with the moderator by checking out
the first lesson on your own branch and then continuing to build up your
own code by following along with the live talk. However because these
lessons are implemented as a collection of branches, it's possible at
any given time to jump ahead or back.

If you're unfamiliar with Git, we have a [Git-Cheatsheet] to help you.

## Lesson Structure


### Lesson 1

*Themes:* beginning, control of runtime behavior through flags

  * `lesson1/0-start` - prints "hello gophers" and exits
  * `lesson1/1-flags` - init sets up a bool flag, prints one message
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

### Lesson 5

*Themes:* select statement, goroutine usage


