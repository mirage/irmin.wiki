## Irmin REST API

The REST API follows the OCaml [API](http://mirage.github.io/irmin/Irmin.html#basics)

### Prefix

- `/tree/<tag>/CMD` applies `CMD` to the persistent branch having the tag name <tag>.

- `/tree/<head>/CMD` applies `CMD` to the temporary branch having `<head>` as head.

- No prefix means the `master` tag: ie. `/CMD` is similar to `/tree/master/CMD`

### Encoding

All the REST calls returns:
- `{ "result" : <json> }` if the call is successful.
- `{ "error": <json> }` if the call raised a server error.

Every string can be hex-encoded: in that case, they will be represented as follows:
```
{ "hex": <hex-string> }
```

### Basics

`<path>` is a `/`-separated list of steps.

```
/read/<path>
/mem/<path>
/update/<path>
/remove/<path>
/list
/remove-rec/<path>
/watch/<path>
/iter
```

`watch` and `iter` returns a stream of objects, so they will keep the connection open. Clients are expected to process the output as soon as it is available.

### Tags

A `<tag>` should be URI-encoded and should not contain `/` characters.

```
/remove-tag/<tag>
/rename-tag/<tag>
/update-tag/<tag>
/merge-tag/<tag>
/watch-tags/<tag>
/clone/<tag>
/clone-force/<tag>
/lca-tag/<tag>
```

### Heads

```
/head
/heads
/update-head/<head>
/merge-head/<head>
/watch-head<head>
/lca-head/<head>
```

### History

```
/export
/import
/history
/graph
```

The raw `.dot` file is available `/graph/graph.dot`