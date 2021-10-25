
The following two examples are functionally the same:

```clojure
(defn handle [req]
  {:status   200
   :headers  {"Content-Type" "text/plain"}
   :body     "Hello World!"})

(serve handle)
```

```clojure
(defn handle [req]
  (res/text "Hello World!"))

(serve handle)
```

## Response Shortcuts

Requests and responses in Biplane are represented with Janet [structs](https://janet-lang.org/docs/data_structures/structs.html) as Biplane uses [read-write-http](https://github.com/m7andrew/read-write-http). You can refer to this library for more details on defining responses, but Biplane provides a few functions to help create common responses:

```clojure
(res/text body &opt status)
```
```clojure
(res/html body &opt status)
```
```clojure
(res/json body &opt status)
```
```clojure
(res/file path &opt content-type)
```
```clojure
(res/redirect location)
```

Each of these functions returns a response struct. `status` is an optional number that represents the HTTP status code. It defaults to `200`. `body` is always a string, meaning that `res/html` and `res/json` do **not** encode the body of your response. Biplane handles headers, paths, and query strings but leaves the body of responses and requests for you to handle seperatly via other libraries or your own solution. More on encoding/decoding an HTTP body later.

## File Response

The response function `res/file` requires further explanation. Given the path to your file as a string, Biplane can automatically handle the following file types: `.txt`, `.css`, `.xml`, `.htm`, `.html`, `.js`, `.json`, `.jpg`, `.jpeg`, `.png`, `.gif`, and `.svg`.

If your file type is not listed, then you will need to specify the content type via the optional argument `content-type`. Read more on content types [here](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types/Common_types). If your needs are more complex, you will need to construct the response yourself.

## Handling JSON, HTML, and Forms.

As stated earlier, Biplane does not touch the body of responses and requests. This is a deliberate choice to reduce dependencies and increase flexibility. To return HTML, you may wish to use a templating library, or a library like [encode-html](https://github.com/m7andrew/encode-html). For JSON, Janet provides [janet-lang/json](https://github.com/janet-lang/json). An example returning JSON might look something like this:

```clojure
(use biplane)
(import json)

(defn app [req]
  (def data {:name "Luke" :age "23"})
  (res/json (json/encode data)))

(serve app)
```

Form data is also passed in the HTTP body, but handling form data is a common task, so Biplane provides an optional `form` module that behaves similarly to Janet's JSON library with `decode` and `encode` functions. Here is an example of reading some form input with a "name" field:

```clojure
(use biplane)
(import biplane/form)

(defn app [req]
  (def data (form/decode (req :body)))
  (print (get data "name")))

(serve app)
```

## Getting Query String Values

The values in a [query string](https://en.wikipedia.org/wiki/Query_string) are available in the request struct. An easy way to access these values is to use the Janet function [get-in](https://janet-lang.org/api/index.html#get-in). Just keep in mind that any query value may not be set, and you should set a default or handle a `nil` value.

```clojure
(use biplane)

(defn app [req]
  (def name (get-in req [:query "name"]))
  (print name))

(serve app)
```
Try running this example and opening something like `http://localhost:8000/?name=Luke` in your browser. You should see "Luke" print in your terminal.

Next: [Routing →](https://github.com/m7andrew/biplane/wiki/Routing)