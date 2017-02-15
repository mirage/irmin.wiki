# Deprecated since 1.0

Update: Irmin 1.0 does not expose a high-level REST interface. The following page is valid for Irmin 0.* series only.

-----


## Irmin REST API

The REST API follows the OCaml [API](http://mirage.github.io/irmin/Irmin.html#basics)

### Branches

Every operation using the REST API is relative to a branch. The branch is encoded as a prefix of the URI path:

- `/tree/<tag>/CMD` applies `CMD` to the persistent branch having the tag name `<tag>`.

- `/tree/<head>/CMD` applies `CMD` to the temporary branch having `<head>` as head.

- The empty prefix relates to the `master` tag: ie. `/CMD` is similar to `/tree/master/CMD`

FIXME: that encoding is subject to change before 1.0, see [#146](https://github.com/mirage/irmin/issues/146)

### Encoding

- All the REST calls return:
  - `{ "version": <value>}` the Irmin version
  - `{ "result" : <json> }` if the call is successful.
  - `{ "error": <json> }` if the call raised a server error.

- Results from calls that stream data start with { "stream" : "start" }, followed by { "version" .. } and a stream of { "result" ... } objects. The stream ends with { "stream" : "end" }.

- Every string can be hex-encoded: in that case, they will be represented as follows:
  ```
  { "hex": <hex-string> }
  ```

- `<path>` is a `/`-separated list of steps
- `<value>` is the JSON representation of the given contents. Paths are represented as lists of strings.

- Tasks can be submitted with every request. The format is { "task" : { "date" : .., "uid" : .., "messages" }
- To POST data in JSON (e.g. in a call to update) the format is { { "task" : ...}, { "params" : string/hex } } 

#### MIME types
POST requests with MIME type "application/octet-stream" will get a reply in binary format. To get a JSON reply use "application/json".

#### Binary format
(not yet documented)

### API

#### Read

Read a file.

```
/read/<path>

-> { "result": <value> }
```

#### Mem

Check if a file exists.

```
/mem/<path>

-> { "result": [true] }
-> { "result": [false] }
```

#### List

List sub-files and directories.

```
/list/<path>

-> { "result": [ <path-1>, ..., <path-n> ] }
```

#### Update

Update a file. JSON POST format: { {"task" ... }, {"params" : string/hex data } }

```
/update/<path>
body: <value>

-> { "result": sha1 }
```

#### Remove

Remove a file.

```
/remove/<path>

-> { "result": [null] }
```

#### Remove-rec

Remove a directory.

```
/remove-rec/<path>

-> { "result": [null] }
```

#### Watch

Watch path changes.

```
/watch/<path>

-> { "result": [ <value-1>, ..., <value-n> ] }
```

The result is a stream of values that the client is expected to handle incrementally. The server will try to keep the connection open.

#### Iter

Iter over all paths.

```
/iter

-> 
{ "result": [ <path-1>] },
{ "result": [ <path-2>] },
...
{ "result": [ <path-n>] }
```

The result is a stream of paths that the client is expected to handle incrementally. The server will try to keep the connection open.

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