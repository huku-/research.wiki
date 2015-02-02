# 1. Unixoids


## 1.1 Common techniques


### 1.1.1 Resource limits

Make sure the product of **RLIMIT_NPROC * RLIMIT_NOFILE** is quite low, so that
a user cannot conduct file descriptor exhaustion attacks (yes, they can lead to
elevation of privilege).


## 1.2 Linux specific mechanisms


### 1.2.1 Control groups

It's not clear if **cgroups** were designed with security in mind. Nevertheless,
they allow for fine grained control of resources offered to groups of system
threads. Careful partitioning of resources may, in turn, allow for applying
strict policies to processes thus hardening the exploitation process. Some ideas
per subsystem are given below.

  * [memory](http://lxr.free-electrons.com/source/Documentation/cgroups/memory.txt)
  
  The memory subsystem can be used to limit user memory available to a thread,
  as well as the total consumption of kernel memory. By monitoring for abrupt 
  increase in RSS size and looking for memory patterns, it may be possible to 
  detect heap spray attacks in browsers.

  > RSS pages are accounted at page\_fault unless they've already been accounted
  for earlier.

  Does it protect against VM space exhaustion via **MEM_NORESERVE**?

  * [freezer](https://www.kernel.org/doc/Documentation/cgroups/freezer-subsystem.txt)

  The various **cgroup** subsystems discussed above constitute a powerful tool
  for isolating resource usage and detecting certain types of anomalies in
  running processes. Multiple routes of action may be taken when a resource 
  violation is detected. The most straightforward action is to kill the
  offending process. A better idea involves a monitoring application that sends
  a **SIGSTOP** and saves a snapshot of the process causing the violation for
  later analysis. The **freezer** subsystem can achieve exactly that without 
  using signals thus avoiding certain problems associated with them.

## 1.3 Apple MacOS X

# 2. Microsoft Windows
