My notes on **software** sandboxing and isolation mechanisms. For information on
hardware features, have a look at [[Intel CPU security features]] and [[ARM CPU security features]].


# 1. General notes

Isolation mechanisms may be present in several layers of a computer system:

Layer|Technology
-----|----------
Application|Userland CPU emulators, ptrace() based emulation, browser sandboxes etc.
OS|cgroups, namespaces, jails, chroot(), jobs, etc.
ISA|VT-x, AMD-V, SGX etc.
Hardware|TPM, TrustZone

# 2. Unixoids


## 2.1 Common techniques


### 2.1.1 Resource limits

Make sure the product of **RLIMIT_NPROC** times **RLIMIT_NOFILE** is lower than the system's maximum
allowed number of file descriptors, so that a user cannot conduct file descriptor exhaustion
attacks (yes, they can lead to elevation of privilege).

For example, on Linux check **/proc/sys/fs/file-max** and **/proc/sys/net/ipv4/ip_local_port_range** and
correlate with **ulimit -a** output.

### 2.1.2 Mount options

Although not intended for isolation purposes, some **mount** options like **ro** and **noexec**
are usually used to restrict **chroot** and other forms of jails. Keep in mind that, unlike
Linux, OpenBSD does allow loading shared libraries from **noexec** partitions.

### 2.1.3 Chroot jails

TODO


## 2.2 Linux specific mechanisms

This section contains notes on various Linux kernel features used by
[LXC](https://linuxcontainers.org/).


### 2.2.1 Control groups

  Use **cgroup.procs** to have all threads of an application transfered in the target control group.
  Otherwise, use **tasks** (see [this](https://www.kernel.org/doc/Documentation/cgroups/cgroups.txt) 
  for more information).

  * [memory](http://lxr.free-electrons.com/source/Documentation/cgroups/memory.txt)
  
    Can be used to limit and monitor user and kernel memory usage. Protects against a bunch of
    attacks involving physical memory exhaustion that may result in local root exploits (I've
    actually seen that in a friend's exploit).

    Probably useful for detecting abrupt increases of memory usage which may be
    the result of heap spraying attacks.

    > RSS pages are accounted at page\_fault unless they've already been accounted
    for earlier.

    Does it protect against VM space exhaustion via **MEM_NORESERVE**?


  * [net\_cls](http://lxr.free-electrons.com/source/Documentation/cgroups/net_cls.txt) & 
    [net\_prio](http://lxr.free-electrons.com/source/Documentation/cgroups/net_prio.txt)

    Allows for classifying network traffic coming from specific control groups.
    Classified traffic can be handled by **tc** and **iptables**.

    To solve [this problem](https://lists.linuxcontainers.org/pipermail/lxc-users/2014-June/007142.html):
      * Install a [recent kernel](https://www.kernel.org/pub/linux/kernel/v3.x/linux-3.18.7.tar.xz)
      * Add support for **CONFIG_NETFILTER_XT_MATCH_CGROUP**
      * Install a [recent snapshot](http://ftp.netfilter.org/pub/iptables/snapshot/iptables-20150226.tar.bz2) 
        of **iptables**

  * [freezer](https://www.kernel.org/doc/Documentation/cgroups/freezer-subsystem.txt)

    Allows for pausing the tasks of a control group. May be useful for monitoring
    daemons which can use this subsystem to take snapshots of tasks that violate
    resource limits.

### 2.2.2 seccomp

Secure Computing Mode (a.k.a. seccomp) can be configured either via **prctl()** or via the **seccomp()** system call.

Code samples can be found in the kernel source tree [here](http://lxr.free-electrons.com/source/tools/testing/selftests/seccomp/) and [here](http://lxr.free-electrons.com/source/samples/seccomp/).

A minimal sample that blocks **getpid()** is shown below:

```c
/* seccomp_example.c
 * huku <huku@grhack.net>
 */
#include <stdio.h>
#include <stdlib.h>
#include <stddef.h>
#include <string.h>
#include <signal.h>
#include <sys/types.h>
#include <sys/prctl.h>
#include <sys/syscall.h>
#include <unistd.h>

#include <linux/filter.h>
#include <linux/seccomp.h>


void handle_bad_syscall(int signum, siginfo_t *si, void *ctx)
{
    printf("Syscall %d (called at %p) denied!\n",
        si->si_syscall, si->si_call_addr);
}

int block_getpid(void)
{
    int ret = -1;

    struct sock_filter filter[] =
    {
        BPF_STMT(BPF_LD | BPF_W | BPF_ABS, offsetof(struct seccomp_data, nr)),
        BPF_JUMP(BPF_JMP | BPF_JEQ | BPF_K, __NR_getpid, 0, 1),
        BPF_STMT(BPF_RET | BPF_K, SECCOMP_RET_TRAP),
        BPF_STMT(BPF_RET | BPF_K, SECCOMP_RET_ALLOW),
    };

    struct sock_fprog fprog =
    {
        sizeof(filter) / sizeof(filter[0]), &filter[0]
    };

    if(prctl(PR_SET_SECCOMP, SECCOMP_MODE_FILTER, &fprog) != 0)
    {
        perror("filter: prctl");
        goto _err;
    }

    ret = 0;

_err:
    return ret;
}

int main(int argc, char *argv[])
{
    int ret = EXIT_FAILURE;

    struct sigaction act;

    memset(&act, 0, sizeof(act));
    act.sa_sigaction = handle_bad_syscall;
    act.sa_flags = SA_SIGINFO;

    sigaction(SIGSYS, &act, NULL);

    /* We need to set `PR_SET_NO_NEW_PRIVS' before using seccomp. */
    if(prctl(PR_SET_NO_NEW_PRIVS, 1, 0, 0, 0) != 0)
    {
        perror("prctl");
        goto _err;
    }

    block_getpid();

    /* Denied! */
    getpid();

_err:
    return ret;
}
```

## 2.3 Apple MacOS X

## 2.4 FreeBSD

# 3. Microsoft Windows

### 3.1 Multiple heaps

According to [this](https://msdn.microsoft.com/en-us/library/ms810603.aspx) article:

> The dynamic heap provides serialization to avoid conflict among multiple threads accessing the same heap.

However multiple heaps can be used for isolation purposes too: 
  * [Isolated Heap & Friends - Object Allocation Hardening in Web Browsers](https://labs.mwrinfosecurity.com/blog/2014/06/20/isolated-heap-friends---object-allocation-hardening-in-web-browsers/)
  * [Significant Flash exploit mitigations are live in v18.0.0.209](http://googleprojectzero.blogspot.gr/2015/07/significant-flash-exploit-mitigations_16.html)

### 3.2 Job objects

### 3.3 Integrity levels

No write-up a-la [Biba](https://en.wikipedia.org/wiki/Biba_Model)?

### 3.4 Protected processes (heavy & light)

No write-down a-la [Bell–LaPadula](https://en.wikipedia.org/wiki/Bell%E2%80%93LaPadula_model)?

### 3.5 Window stations

See [this](http://mscerts.wmlcloud.com/windows/Windows%20Sysinternals%20%20%20Windows%20Core%20Concepts%20-%20Sessions,%20Window%20Stations,%20Desktops,%20and%20Window%20Messages.aspx).

### 3.6 Desktops

See [this](http://mscerts.wmlcloud.com/windows/Windows%20Sysinternals%20%20%20Windows%20Core%20Concepts%20-%20Sessions,%20Window%20Stations,%20Desktops,%20and%20Window%20Messages.aspx).


# 4. Literature

  * Application specific sandboxes
    * Browsers
      * [Chromium sandbox design principles](https://www.chromium.org/developers/design-documents/sandbox)
      * [Security/Sandbox](https://wiki.mozilla.org/Security/Sandbox) at MozillaWiki
    * Microsoft Office
      * [Understanding the Microsoft Office 2013 Protected View Sandbox](https://labs.mwrinfosecurity.com/system/assets/1015/original/Understanding_The_Microsoft_Office_2013_Protected_View_Sandbox.pdf)
  * Implementations
    * F-Secure's [see](https://github.com/F-Secure/see)
  * Other
    * [Sandboxing](http://www.kernelthread.com/publications/security/sandboxing.html) at kernelthread.com

# 5. Thanks

Thanks fly to [argp](https://github.com/argp), [fotisl](https://github.com/fotisl)
and [dcbz](https://github.com/dcbz) for their ideas and contributions.
