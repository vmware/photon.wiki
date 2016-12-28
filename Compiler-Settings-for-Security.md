Photon OS incorporates key compiler settings that improve the security of userspace executables and libraries. The following compiler settings apply to nearly all packages in Photon OS. 

**Strong protection against buffer overflow attacks.** Photon OS builds all executables with the `-fpie` and `-fPIE` flags to generate position independent code. In these flags, "pie" stands for position independent executable. 

When Photon OS executes the `ld` command to load a program, Photon OS also uses the `pie` option to set the code as a position independent variable.

Photon OS uses address space layout randomization (ASLR) in the kernel to randomize the userspace address layout, a security technique that helps protect against buffer overflow attacks. ASLR prevents an attacker from going to an exploitable function in memory by randomizing the address space position of an executable. Placing the body of an executable in a random address in memory helps prevent return-to-libc-type attacks on a program, especially programs with static libraries. 

**Strong stack-smashing protection in the GNU Compiler Collection (GCC).** Stack-smashing protection inserts buffers after local pointers and function arguments in the stack frame to reduce the corruption of pointers. Because a corrupt pointer can provide access to arbitrary memory locations, reducing the corruption of pointers improves security by helping to prevent access to arbitrary memory locations. 

Photon OS implements the `-fstack-protector-strong` flag to balance security and performance. Although the `-fstack-protector-strong` flag protects more kinds of vulnerable functions than `-fstack-protector`, it does not protect every function, yielding better performance than `-fstack-protector-all`. 

**Extensive checking for buffer overflows in GCC functions that perform operations on memory and strings.** By implementing the `-D_FORTIFY_SOURCE=2` compiler flag for the GNU Compiler Collection (GCC), Photon OS protects C and C++ code when it is compiled and when it is run. 

The `-D_FORTIFY_SOURCE=2` flag imposes best practices for libc functions by checking buffer lengths and memory regions when code is compiled or run. Part of the power of the `-D_FORTIFY_SOURCE=2` flag stems from its ability to improve security by preventing common buffer overflows with no or non-measurable runtime overhead. The `-D_FORTIFY_SOURCE=2` features improves security because an undetected buffer overflow could, for instance, give an attacker the opportunity to exploit a flaw in a program while copying a string or performing some other function. 

**Preventing overwrite attacks with `-z relro`.** Photon OS hardens the process of building and loading a program by implementing the `-z relro` parameter for the `ld` command. This option changes several ELF memory sections to read-only before turning control over to the program, helping to thwart some types of Global Offset Table and `.dtors` overwrite attacks. The Executable and Linkable Format (ELF) is a standard format for executables, object code, shared libraries, and core dumps.

**Resolving all dynamic symbols with `-z now` before marking them read-only.** Photon OS hardens the process of loading a program by implementing the `-z now` parameter for the `ld` command to resolve dynamic symbols so that the complete Global Offset Table can be marked read-only by the `-z relro` option. The Global Offset Table, or GOT, holds absolute addresses in private data to protect the position-independence and shareability of a program's code.

**Hiding kernel pointers with `kptr_restrict`.** Photon OS uses the `kptr_restrict` setting to place restrictions on the kernel addresses exposed through `/proc` and other interfaces. This setting hides exposed kernel pointers to prevent attackers from exploiting kernel write vulnerabilities.
