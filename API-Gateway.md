# Overview

[API-Gateway](http://microservices.io/patterns/apigateway.html) - is a [microservices pattern](http://microservices.io/patterns/microservices.html) for building of the single entry point for all other APIs and encapsulate the internal system architecture.

The API Gateway is responsible for:
 * routing of request to other services
 * protocol tranlation
 * authentication and authorization
 * rate limits
 * logging
 * caching

# Existing solutions

## Services

#### Tyk
* Web-site: https://tyk.io/
* Programming Language: Go

#### Kong
* Web-site: https://getkong.org/
* Programming Language: Lua

## Libraries

#### Haxl
* Web-site: https://github.com/facebook/Haxl
* [The Story of Haxl](https://code.facebook.com/posts/302060973291128/open-sourcing-haxl-a-library-for-haskell/) explains how Haxl came about at Facebook, and discusses our particular use case.

#### GraphQL
* Web-site: http://graphql.org/
* [Presentation video](https://www.youtube.com/watch?v=9sc8Pyc51uU)
* [Unofficial Relay FAQ (by Greg Hurrell)](https://gist.github.com/wincent/598fa75e22bdfa44cf47)

A data query language and runtime