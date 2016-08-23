**Warning: that page is out-of-date if you are using Irmin >= 0.10**

## API Version: 0.9

This is a draft write-up on using the Irmin API. Please
feel free to edit it and provide your own examples/explanations.

* See also: [API documentation](https://mirage.github.io/irmin/index.html)

### Initialise Irmin git store

```ocaml

open Lwt

moddule Store = Irmin.Basic (Irmin_unix.Irmin_git.FS) (Irmin.Contents.String)
```

The above line uses the `Irmin.Basic` functor to create a Irmin
basic store, persisted on disk using the Git format (`Irmin_git.FS`) and
with store content of type string (`Irmin.Contents.String`).

```ocaml
let config = Irmin_git.config ~root:"/tmp/irmin/test" ~bare:true ()
```

This above line defines the configuration of an Irmin store. It says that
the Git repository should be stored in "/tmp/irmin/test" and that the
repository is bare (ie. the filesystem will **not** reflect the contents
of the store).

We then create the actual store and update it with new key/values.

```ocaml
  Store.create config Irmin_unix.task >>= fun t ->
  Store.update (t "t: Update dir/1") ["dir";"1"] "Hello world!" >>= fun () ->
  Store.update (t "t: Update dir/2") ["dir";"2"] "Hi!"          >>= fun () ->

```

A "task" holds information used as metadata in commits (date, author,
log message, etc).  `Irmin_unix.task` fills in the date and author
automatically for you.

In the above, "t: Update 1.txt" specifies the commit message. The
string is passed to `Irmin_unix.task` to create the a task, and this
is then used to create a `Store.t`.

### Views

A view is a in-memory, temporary and efficient representation of a
subtree of an Irmin store. Views have number of applications. They are
particularly useful to perform atomic operations on the store:

```ocaml
module View = Irmin.View(Store)

let () =
  Store.create config Irmin_unix.task >>= fun t ->
  Irmin.with_hrw_view (module View) (t "Creating a transaction") ~path:[] `Merge
  (fun v ->
    View.update v ["dir"; "3"] "Hello" >>= fun () ->
    View.read v ["dir";"1"] >>= function
    | Some _ -> return () (* Already set *)
    | None     -> View.update v ["dir";"2"] "Bye!"
  ) >>= function
  | `Conflict msg -> failwith msg
  | `Ok () -> return ()
```

#### Listing sub-paths

```ocaml
View.list v path >>= fun t2s ->
  let t2s = List.map (function
      | [i] -> int_of_string i
      | _   -> assert false
    ) t2s
```

The above code is an example of how *View.list* can be used. It
retrieves the keys associated with the path ([]) and then applies them
to a map function that converts them to a list of ints.

Very important notes, as discussed in #173: ```View.list``` returns a
list of sub-paths associated with the key.

For example:

If your data structure

```
 ----  KEY---        -Value-
Node2/AM/tuples/1 ---> tuple
Node2/AM/tuples/2 ---> tuple
Node2/AM/tuples/3 ---> tuple
```

```ocaml
 View.list v ["Node2"; "AM"; "tuples"] >>= fun key_list ->
```

```key_list``` will contain:

```
[ [ "Node2"; "AM"; "tuples"; "1" ];
  [ "Node2"; "AM"; "tuples"; "2" ];
  [ "Node2"; "AM"; "tuples"; "3" ]; ]

```

So in order to retrieve the last element of the list instead of
assuming these contains only one element one can use:

```ocaml
snd (Irmin.Path.String_list.decons k)
```

**Irmin.Path.String_list.decons k** returns a pair (head, path)

#### Updating contents

```ocaml
  View.empty () >>= fun v ->
  Lwt_list.iteri_s (fun i t2 ->
      let i = string_of_int i in
      View.update v [i;"x"] t2.x >>= fun () ->
      View.update v [i;"y"] (string_of_int t2.y);
    ) t >>= fun () ->
  return v
```


#### Reading contents

```ocaml
View.read_exn v [i;"x"] >>= fun x ->
```

### Sync

```ocaml
  Store.create config Irmin_unix.task >>= fun t ->
  let upstream = Irmin.remote_uri "https://github.com/mirage/irmin.git" in
  Store.pull_exn (t "Sync with upstream store") upstream `Update >>= fun () ->
  Store.read_exn (t "get the README") ["README.md"]
```

### Custom merge

See [custom merge
example](https://github.com/mirage/irmin/blob/master/examples/custom_merge.ml)
in the
[examples](https://github.com/mirage/irmin/blob/master/examples/custom_merge.ml)
folder.

To support custom merge we need to implement the [CONTENTS
signature](http://mirage.github.io/irmin/Irmin.Contents.S.html) which
includes the merge function, used by Irmin to merge custom content.

```ocaml
module type CONTENTS =
sig
  type t
  val merge: Path.t -> t option Irmin.Merge.t
  ...
end
```

`Path.t` is the name of the path which is being merged: this means
that the merge function can be parametrised by filename
extensions. The
[Irmin.Merge.t](http://mirage.github.io/irmin/Irmin.Merge.html#TYPEt)
constructor models 3-way merge functions, with lazy computation of the
lower common ancestor (`old`):

```
type 'a promise = unit -> 'a option result Lwt.t
type 'a t = old:'a promise -> 'a -> 'a -> 'a result Lwt.t
```

An example of mergeable counters is the following:

```ocaml
open Irmin.Merge.OP
type t = int
let get = function None -> 0 | Some i -> i
let merge _ ~old x y =
  old () >>| fun old ->
  let old = match old with None -> 0 | Some o -> get o in
  ok (Some (get x + get y - old))
```