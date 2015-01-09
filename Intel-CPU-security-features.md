# Intel CPU security features

List of Intel CPU security features along with short descriptions taken from the Intel manuals.

### SMAP (Supervisor Mode Access Protection) ([PDF](http://www.intel.com/content/www/us/en/processors/architectures-software-developer-manuals.html))

**CR4.SMAP** allows pages to be protected from supervisor-mode data accesses. If
**CR4.SMAP = 1**, software operating in supervisor mode cannot access data at
linear addresses that are accessible in user mode. Software can override this
protection by setting **EFLAGS.AC**. Section 4.6 explains how access rights are
determined, including the definition of supervisor-mode accesses and user-mode
accessibility.

### SMEP (Supervisor Mode Execution Protection) ([PDF](http://www.intel.com/content/www/us/en/processors/architectures-software-developer-manuals.html))

**CR4.SMEP** allows pages to be protected from supervisor-mode instruction
fetches. If **CR4.SMEP = 1**, software operating in supervisor mode cannot fetch
instructions from linear addresses that are accessible in user mode. Section
4.6 explains how access rights are determined, including the definition of
supervisor-mode accesses and user-mode accessibility.

### MPX (Memory Protection Extensions) ([PDF](https://software.intel.com/sites/default/files/managed/0d/53/319433-022.pdf))

Intel MPX introduces new bounds registers and new instructions that operate on
bounds registers. Intel MPX allows an OS to support user mode software
(operating at **CPL = 3**) and supervisor mode software (**CPL < 3**) to add
memory protection capability against buffer overrun. It provides controls to
enable Intel MPX extensions for user mode and supervisor mode independently.
Intel MPX extensions are designed to allow software to associate bounds with
pointers, and allow software to check memory references against the bounds
associated with the pointer to prevent out of bound memory access (thus
preventing buffer overflow).

### SGX (Software Guard Extensions) ([PDF](https://software.intel.com/sites/default/files/329298-001.pdf))

These extensions allow an application to instantiate a protected container,
referred to as an enclave. An enclave is a protected area in the application’s
address space (see Figure 1-1), which provides confidentiality and integrity
even in the presence of privileged malware. Accesses to the enclave memory area
from any software not resident in the enclave are prevented.