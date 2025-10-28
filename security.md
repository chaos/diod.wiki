### DIOD security

`diod` optionally uses [MUNGE](https://github.com/dun/munge) for authentication.
Briefly, a MUNGE credential is a user's uid and gid plus optional payload,
encrypted using a secret shared between client and server, then base64
encoded.

The `diodmount` mount helper (typically installed as `/sbin/mount.diod`) establishes
a connection with the server and performs the following handshake in user space:
```
Tauth afid uname aname n_uname
Rauth aqid
Twrite afid offset count <munge cred>
Rwrite count
Tattach fid afid uname aname n_uname
Rattach qid
Tclunk afid
Rclunk
```
After this handshake, assuming the crediential is authenticated on the server,
`diod` associates the autenticated `uname` with the connection and will accept
future `Tattach` requests for that user with `afid` set to -1.  Furthermore,
if the user was root, and the server is configured for multiuser, future
`Tattach` requests for other users are also accepted without authentication.

The mount helper then makes the `mount(2)` system call, passing the server-connected
file descriptor(s) into the kernel as a mount option.  The v9fs client makes
future `Tattach` requests with `afid` set to -1.

#### public mounts

When a file system is mounted with
```
diodmount host:path dir
```
v9fs receives the following mount options:
```
access=user,uname=<root MUNGE cred>
```
In this mode, root is authenticated at mount time, and each new user that
accesses the file system is introduced with a new _attach_, without credential,
but since the original _attach_ was root, it is accepted.

On server side, requests can be associated by fid with the original
_attach_.  The `setfsuid(2)`, `setfsgid(2)`, and `setgroups(2)` system calls
are used to change the identity of the server work crew thread (running as
root) before handling a particular I/O request.  The host file system then
accepts or denies the request based on this identity.

#### private mounts

When a file system is mounted with
```
diodmount -p -u user host:path dir
```
v9fs receives the following mount options:
```
access=<uid of user>,uname=<user MUNGE cred>
```
Other users are unconditionally denied access to the file system by
the client so only the initial _attach_ is required.

In this mode the server can actually run all the time as the user.
`diodmount` arranges this by first contacting the `diodctl` superserver,
requesting that it run an instance of the `diod` server for _user_ and
obtaining a port to contact it on.  The new `diod` server drops its root
privileges, then only accepts _attach_ messages from _user_.

It is worth mentioning that modern Linux kernels implement private
file system namespaces similar to those described in
[The Use of Name Spaces in Plan 9](http://plan9.bell-labs.com/sys/doc/names.html)
by Pike _et al_.
With linux *unshare* system calls in the right places, it is possible to have
multiple users sharing a compute node, each with a private set of `diod`
mounts that are unmounted implicitly when their job terminates.

#### diodctl

The `diodctl` superserver implements a 9P synthetic file system.
Its purpose is to spawn private instances of *diod* on demand that can
be shared across multiple clients.  `diodctl` runs as root and accepts MUNGE
authentication just like `diod`.  It contains three synthetic files:
_ctl_, _server_, and _exports_.

`diodmount` requests a private server for _user_ by:

* mounting the `diodctl` file system, which generates a MUNGE-authenticated _attach_ for _user_
* writing "new" to _ctl_
* reading the port number of the private server from _server_
* mounting the private server as _user_

The "new" request is a no-op if a server is already running as _user_.
Otherwise, `diodctl` spawns an instance of `diod` as root, passing _user_'s 
uid on its command line.  `diod` drops its root identity and becomes
_uid_, then awaits mount requests.

The _exports_ file simply provides a mechanism for `diodmount` to list the
available exports.  In the future, other synthetic files may be added to
`diodctl`, e.g. to facilitate performance monitoring or batch system
management of I/O resources.
