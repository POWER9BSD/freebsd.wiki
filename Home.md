# Project set up bring powerpc64 to feature & performance parity with amd64

## Desired features 
- ifunc support - **DONE**
- radix mmu pmap  -- **DONE**
- superpages - **WIP** (mattmacy)
- clang7 support - **WIP** (bdragon28)
- `EARLY_AP_STARTUP` - WIP (bdragon28)
- kernel minidump - WIP (mattmacy)
- PMC - WIP (mattmacy)
- Lock optimization - WIP (mattmacy)
  - Want to add better adaptive backoff

- stabilize MSIX with newer compilers
- NUMA (markj?)
- NMI semantics
- TLS
- bhyve support
- Mtrace support (commuter support)
- BGE iflib (netmap & performance) -- needed for pfSense
- kexec support
- XIVE support