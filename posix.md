### summary POSIX Compliance

Issues of non-compliance present in release 1.0:

* _seekdir(2)_ and _telldir(2)_ are unimplemented.
* _flock(2)_ without `LOCK_NB` is not supported, see [Advisory Locking wiki page](https://github.com/chaos/diod/wiki/locking).
* _fcntl(2)_ advisory locks are implemented in terms of _flock(2)_ and don't support fine grained record locking, see [Advisory Locking wiki page](https://github.com/chaos/diod/wiki/locking).
* Open modes `O_DIRECT` and `O_SYNC` are not supported.
* Extended attributes are unimplemented, e.g. the _getxattr(2)_, _lgetxattr(2)_, and _fgetxattr(2)_, _listxattr(2)_, _removexattr(2)_ system calls will all return `ENOTSUP`.
* ACL's, implemented in terms of extended attributes on Linux, are unimplemented, though of course existing ACL permissions are respected by the server.
