This is a draft write-up on using the Irmin API. It is based on personal experience/understanding as well as any available documentation scattered around the net and this repository. Please feel free to edit it and provide your own examples/explanations.


# Initilise Irmin git store

```ocaml

open Lwt
  
open Irmin_unix


module Store = Irmin.Basic (Irmin_git.FS) (Irmin.Contents.String);;

```

The above line uses the Basic functor to create the Store module which will store content of type String.

```ocaml
let config = Irmin_git.config ~root:"/tmp/irmin/test" ~bare:true ();;
```

This above love creates a configuration variable.

```ocaml
Store.create store config task >>= fun t ->

  Irmin.update (t "t: Update 1.txt") ["root";"misc";"1.txt"] "Hello world!" >>= fun () ->
  Irmin.update (t "t: Update 2.txt") ["root";"misc";"2.txt"] "Hi!" >>= fun () ->

```

We then create the actual store and update it with new key/values.

```ocaml
 Irmin.update (t "t: Update 1.txt") 
```

The above specifies the commit mesaage "t: Update 1.txt"

