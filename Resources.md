Below is a list of things you can use to learn more about Go and to stay up-to-date with developments in the community.

## Sites to Learn from
* [A Tour of Go](https://tour.golang.org) - the online version of the tour you ran locally in Pre Work
* [Effective Go](https://golang.org/doc/effective_go.html) - a document from the Go authors that gives tips and explanations for writing clear, idiomatic Go code
* [Go by Example](https://gobyexample.com) - a huge collection of practical examples, arranged by topic
* [Official Go Blog](https://blog.golang.org) - the official blog of the language. Full of articles elucidating features of the language and their usage
* [Golang Weekly](https://golangweekly.com) - a newsletter rather than a site, this weekly email contains a roundup of new libraries, blog posts, etc to help you stay current

## Books
* [The Go Programming Language](https://www.amazon.com/Programming-Language-Addison-Wesley-Professional-Computing/dp/0134190440)
* [Go in Action](https://www.amazon.com/Go-Action-William-Kennedy/dp/1617291781/)
* [Writing an Interpreter in Go](https://interpreterbook.com)

## Finding Projects / Staying Current
* [Go Time](https://changelog.com/gotime) - an excellent weekly podcast by the organizers of GopherCon
* [Awesome Go](https://awesome-go.com) - a categorized, curated list of Go-based projects and libraries
* [Curated Go](https://twitter.com/curatedgo) - a Twitter account that posts useful links to projects, blog posts, etc


## Videos
* [Go Concurrency Patterns](https://www.youtube.com/watch?v=f6kdp27TYZs) - Rob Pike gives an excellent talk on how to implement common concurrency patterns in Go. This is a *must* for a new Go programmer!
* [The Scandalous Story of the Dreadful Code Written by the Best of Us](https://www.youtube.com/watch?v=-wYLmsizBc0) - Katrina Owen gives a truly excellent talk on a refactoring task at her company. This teaches some great patterns for refactoring code in Go and is just generally an excellent talk on real-world Go.
* [Do Not Fear First-Class Functions](https://www.youtube.com/watch?v=5buaPyJ0XeQ) - Dave Cheney de-mystifies first-class functions in Go by demonstrating a variety of use cases and useful patterns.

## Must-Have Packages
Here's a short list of some packages that you will want to use in many, many projects:

* [pkg/errors](https://github.com/pkg/errors) - add context to the stdlib's `error`. Extremely useful in just about any project.
* [Logrus](https://github.com/sirupsen/logrus) - excellent, full-featured pluggable structured logging package
* [Cobra](https://github.com/spf13/cobra) - CLI package used by just about any Go CLI tool you can name, including `docker`, `kubectl`, etc
* [Viper](https://github.com/spf13/viper) - from the maker of Cobra. A sophisticated package for encapsulating your application's configuration.
* [sqlx](https://github.com/jmoiron/sqlx) - general-purpose extensions to the stdlib's `database/sql` package. Not an ORM, but easier than dealing with the raw driver in the stdlib.
* [testify](https://github.com/stretchr/testify) - assertion library -- a must-have to make writing tests easier

