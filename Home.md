
> This documentation assumes you have basic knowledge of HTTP requests, responses, and headers. 

Biplane is a stripped down HTTP/1.1 framework for [Janet](https://janet-lang.org). Biplane is great for small projects or when you want to mix and match libraries. Biplane aims to give you just enough to get off the ground, but leaves the rest to you. 

At a high level, Biplane has two functions: `serve` and `send`.

## Serve

```clojure
(serve handler &opt host port)
```

The function `serve` starts an HTTP server. It takes the following arguments:

* `handler` is a function that you define. Your handler function must take a *request* and return a *response*. You might modify or log the *request* before you return a *response*. If you return `nil` from your handler, the *response* will default to an empty `404` response.
* `host` is an optional string that sets the host for your server. Defaults to `"localhost"`.
* `port` is an optional number that sets the port for your server. Defaults to `8000`.

## Send

```clojure
(send request)
```

The function `send` sends a *request* to another HTTP server and returns a *response* or `nil` if there was no response.

Next: [Making a Response →](https://github.com/m7andrew/biplane/wiki/Making-a-Response)