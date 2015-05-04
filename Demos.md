## Demos

### Prepare the demo

From the top-level directory of the Irmin source code:

```
$ opam install -t irmin          # install the deps
$ ./configure --enable-examples  # enable the tests
$ make                           # compile the tests

# start the http server in the background
$ ./main.native init -d --root=/tmp/irmin/test &
$ open http://127.0.0.1:8080/graph
```

(note that the display will initially be empty)

Run the demo commands and look at their effect on the store by looking
at your browser. The displayed graph shows the graph of commits (in
blue) and the tags (in green). New commits are displayed in
orange. The graph is updated automatically every second. Use
`graph?full=1` to see the full graph, including tree and blob objects.
Use `graph?depth=n` to set the depth of the graph to `n`.

You can set `DEBUG=1` to see the debug outputs of any of the demo.

### Custom Merges

This demo shows an example of 3-way merges. The user-defined contents are log
files, seen as a sequence of timestamped log lines.

```
$ ./custom_merge.native
```

The command tries to merge 2 log files by:

1. find the lowest common ancestor of the 2 files
2. find the latest timestamp in that file
3. scan the 2 files to filter-out new timestamped lines
4. order and concatenate the new timestamped to the common ancestor log file

### Deployment

This demo show an example of a the contents of the filesystem of a VM used in a
staged deployment. For this demo, use `graph?full=1` to watch the full graph in
your browser.

```
$ ./deploy.native # show the demo options
```

#### Provision

```
$ ./deploy.native provision
```

A VM is automatically provisioned by cloning a gold image.

#### Configure

```
$ ./deploy.native configure
```

A sysadmin logs into the VM and configure the DNS options. The sysadmin sets up
an environment for local development (`dev`) and for production (`prod`) (which
are identical here). The production system goes live.

#### Attack

```
$ ./deploy.native attack
```

An attacker manages to get into the VM to change the DNS configuration and
overwrite `/bin/sh` with a custom script.

#### Revert

```
$ ./deploy.native revert
```

The sysadmin can now see that the `dev` and `prod` tags do not point to the same
contents anymore. He can inspect the file-system history, audit the changes and
revert to a valid point in time.

### Sync

This demo clones [ocaml-git](https://github.com/mirage/ocaml-git) locally and
show the contents of `README.md`.

```
$ ./sync.native
```

### Process

This demo shows two concurrent processes which synchronize over a shared Irmin
store. It's better to use `/graph?depth=10` for this demo.

```
./process.native
```