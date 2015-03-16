## High-level Roadmap for 1.0

The 1.0 release of Irmin should demonstrate the benefits of using a Git-like model to store application data. 
This pages documents what needs to be done before the release.

### Portability

- Integrate with the Xen backend of Mirage. [#107](https://github.com/mirage/irmin/issues/107)
- Compile with `js_of_ocaml` and add a local storage backend. [#117](https://github.com/mirage/irmin/issues/117)

### Scalability

- Improve consistency and performance of the watch API [#124](https://github.com/mirage/irmin/issues/124)
- Implement a simple GC [#71](https://github.com/mirage/irmin/issues/71)

### Security

- Add a simple access control policy for the REST API [#149](https://github.com/mirage/irmin/issues/149)

### Web UI

- Document the high-level JSON API. [#80](https://github.com/mirage/irmin/issues/80)
- Add a proper web interface (similar to git-web or Github) [#80](https://github.com/mirage/irmin/issues/148)

### Applications

- Update the mergeable [queues](https://github.com/mirage/merge-queues) and [ropes](https://github.com/mirage/merge-ropes) and add testing automation to be sure they are kept in sync with API changes.
- Implement a simple distributed log server. [#82](https://github.com/mirage/irmin/issues/82)
- Review and be sure that 1.0 still works for the various first users:
    - [irmin+xenstore](https://github.com/mirage/ocaml-xenstore-server)
    - [irmin+imap](https://github.com/gregtatcam/imaplet-lwt)
    - [irmin+moanaML](https://github.com/yansh/MoanaML)