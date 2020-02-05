Things we would like TestRIG to do better:

* Report all bits of a capability write back, not just 64 bits.

* PERMIT_(LOAD|STORE)_CAPABILITY tag stripping vs trapping.

* Always check xCAUSE for traps.

* Check writes to floating point registers (i.e. implement the floating point extension to RVFI that's already been defined by Wolf).

* Generate compressed instructions (extension C). This isn't just about adding extra instructions; some additional plumbing may be needed to feed 16-bit instructions into the system under test.