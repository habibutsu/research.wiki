# Overview

[API-Gateway](http://microservices.io/patterns/apigateway.html) - is a [microservices pattern](http://microservices.io/patterns/microservices.html) for building of the single entry point for all other APIs and encapsulate the internal system architecture.

The API Gateway is responsible for:

* Transport
 * Transformation of content
 * Routing - mapping URL
 * Batching and chaining

* Balancing
 * Distribute requests by nodes
 * Rate limits and etc.

* Security
 * Authorization
 * Authentication

* Service functions
 * Caching
 * Logging
 * Monitoring

# Existing solutions

## Services

#### ApiAxle

A free, locally hosted API management solution. A proxy for your api, statistics for your api & a powerful api of its own.

* Web-site: http://apiaxle.com/
* Github: https://github.com/apiaxle/apiaxle/
* Programming Language: **CoffeeScript**

#### Tyk
* Web-site: https://tyk.io/
* Programming Language: **Go**

#### Kong
* Web-site: https://getkong.org/
* Programming Language: **Lua**

#### API Umbrella

API Umbrella is an open source API management platform for exposing web service APIs.

* Web-site: http://apiumbrella.io/
* Programming Language: **Lua**

#### WSO2 API Manager
* Web-site: http://wso2.com/api-management/try-it/
* Programming Language: **Java**

#### Rackla

* Web-site: http://rackla.org/
* Programming Language: **Elixir**

#### vamp

Vamp, or the Very Awesome Microservices Platform, takes the pain out of running complex and critical service based architectures.

* Web-site: http://vamp.io/
* Programming Language: **Go**

#### Zuul

Zuul is an edge service that provides dynamic routing, monitoring, resiliency, security, and more.

* Web-site: https://github.com/Netflix/zuul
* Programming Language: **Java**


## Libraries

#### API Blueprint

API Blueprint. A powerful high-level API description language for web APIs.

* Web-site: https://apiblueprint.org/

#### swagger

Swagger is a simple yet powerful representation of your RESTful API.

* Web-site: http://swagger.io/

#### Haxl
* Web-site: https://github.com/facebook/Haxl
* Programming Language: Haskell
* [The Story of Haxl](https://code.facebook.com/posts/302060973291128/open-sourcing-haxl-a-library-for-haskell/) explains how Haxl came about at Facebook, and discusses our particular use case.
* [There is no Fork: an Abstraction for Efficient, Concurrent, and Concise Data Access](http://community.haskell.org/~simonmar/papers/haxl-icfp14.pdf)
* [ICFP 2014: There is no Fork: Abstraction for Efficient, Concurrent, Concise Data Access](https://www.youtube.com/watch?v=jG9PWdV1wso) (Video)
* [The Haxl Project at Facebook](http://www.cs.ox.ac.uk/ralf.hinze/WG2.8/31/slides/simon.pdf) (Slides)

#### Stitch

Library for composing RPC services (**not open-sourced**)

* Programming Language: Scala
* [Introducing Stitch](https://engineering.twitter.com/university/videos/introducing-stitch)

#### Muse

* Programming Language: Clojure
* Web-site: https://github.com/kachayev/muse


#### GraphQL
A data query language and runtime

* Web-site: http://graphql.org/
* [Presentation video](https://www.youtube.com/watch?v=9sc8Pyc51uU)
* [Unofficial Relay FAQ (by Greg Hurrell)](https://gist.github.com/wincent/598fa75e22bdfa44cf47)


#### OData
An open protocol to allow the creation and consumption of queryable and interoperable RESTful APIs in a simple and standard way.

* Web-site: http://www.odata.org/


#### Querydsl
Unified Queries for Java. Querydsl is compact, safe and easy to learn.

* Web-site: http://www.querydsl.com/

#### RSQL / FIQL parser

Parser for RSQL / FIQL – query language for RESTful APIs

* Web-site: https://github.com/jirutka/rsql-parser
* Programming Language: Java

## Other usefull links

* [Amazon API Gateway](https://aws.amazon.com/api-gateway/)
* [Reactive Programming in the Netflix API with RxJava](http://techblog.netflix.com/2013/02/rxjava-netflix-api.html)
* [Combining Deep and Shallow Embedding for EDSL](http://www.cse.chalmers.se/~emax/documents/svenningsson2013combining.pdf)
* [ReactiveX](http://reactivex.io/) - An API for asynchronous programming with observable streams
* [A Practical Theory of Language-Integrated Query](http://homepages.inf.ed.ac.uk/slindley/papers/practical-theory-of-linq.pdf)
* [Typed Tagless Interpretations and Typed Compilation](http://okmij.org/ftp/tagless-final/)
* [Finally, Safely-Extensible and Efficient Language-Integrated Query](http://okmij.org/ftp/meta-programming/quel.pdf) (Quel)
* [A Concurrency Monad Based on Constructor Primitives](http://www.diss.fu-berlin.de/docs/servlets/MCRFileNodeServlet/FUDOCS_derivate_000000000279/tr-b-95-01.pdf)
* [FUNCTIONAL PEARLS - A Poor Man's Concurrency Monad](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.39.8039&rep=rep1&type=pdf)
* [Applicatives, Monads and Concurrency](https://tangledw3b.wordpress.com/2015/02/12/applicatives-monads-and-concurrency/)
* [Theorems for free! - Philip Wadler](http://www.mpi-sws.org/~dreyer/tor/papers/wadler.pdf) (fmap = liftM)
* [Cypher Query Language](http://neo4j.com/developer/cypher-query-language/) (neo4j)
* [Graph Databases for Beginners: Why a Database Query Language Matters](http://neo4j.com/blog/why-database-query-language-matters/) (Neo4j Blog)
* [Query Languages for Graph Databases](http://users.dcc.uchile.cl/~pbarcelo/wood.pdf)