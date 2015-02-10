# 1. Unixoids


## 1.1 Common techniques


### 1.1.1 Resource limits

Make sure the product of **RLIMIT_NPROC * RLIMIT_NOFILE** is quite low, so that
a user cannot conduct file descriptor exhaustion attacks (yes, they can lead to
elevation of privilege).


## 1.2 Linux specific mechanisms

This section contains notes on various Linux kernel features used by
[LXC](https://linuxcontainers.org/).


### 1.2.1 Control groups

  * [memory](http://lxr.free-electrons.com/source/Documentation/cgroups/memory.txt)
  
  Can be used to limit and monitor user and kernel memory usage.

  Probably useful for detecting abrupt increases of memory usage which may be
  the result of heap spraying attacks.

  > RSS pages are accounted at page\_fault unless they've already been accounted
  for earlier.

  Does it protect against VM space exhaustion via **MEM_NORESERVE**?


  * [net\_cls](http://lxr.free-electrons.com/source/Documentation/cgroups/net_cls.txt)

  Allows for classifying network traffic coming from specific control groups.
  Classified traffic can be handled by **tc** and **iptables**.

  Unfortunatelly, **iptables** is
  [buggy](https://lists.linuxcontainers.org/pipermail/lxc-users/2014-June/007142.html),
  renderring the whole **net_cls** subsystem useless.


  * [freezer](https://www.kernel.org/doc/Documentation/cgroups/freezer-subsystem.txt)

  Allows for pausing the tasks of a control group. May be useful for monitoring
  daemons which can use this subsystem to take snapshots of tasks that violate
  resource limits.


## 1.3 Apple MacOS X

# 2. Microsoft Windows
