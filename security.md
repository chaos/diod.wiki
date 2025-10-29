### DIOD security

`diod` optionally uses [MUNGE](https://github.com/dun/munge) for authentication.
Briefly, a MUNGE credential is a user's uid and gid plus optional payload,
encrypted using a secret shared between client and server, then base64
encoded.

The mount helper (typically installed as `/sbin/mount.diod`) establishes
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
file descriptor(s) into the kernel as a mount option.  The v9fs client, which always
sets `afid` to -1, then re-introduces itself with `Tattach`.  The attach is accepted
by the server as described above.  In `access=user` mode, additional `Tattach` requests
are sent on behalf of each new user that accesses the file system.

The server keeps the users straight by tracing each `fid` in an I/O request back to
the original `Tattach` credentials.   The `setfsuid(2)`, `setfsgid(2)`, and
`setgroups(2)` system calls ensure that the server worker thread handling the
request executes with appropriate credentials.

`diod` can also run in single user mode.  In this mode, the server is
started as the target user and all the server worker threads run with their original
credentials.  The v9fs client would typically use `access=UID,uname=USERNAME`,
sending a `Tattach` as USERNAME, and preventing users other that UID from accessing
the file system.