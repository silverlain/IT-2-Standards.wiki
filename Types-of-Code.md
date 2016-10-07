# [September 2016] Machine Code
Code that uses the byte-code instructions which a machine's processor understands and executes directly. All other code must be translated into machine code before the machine can execute it.

# [September 2016] Native Code
Sometimes used in place of Machine Code, other times used in place of Unmanaged Code

# [September 2016] Unmanaged Code
Code written in a language like C or C++, which is compiled directly into machine code, which has no run-time checks and must manually handle issues such as allocating and deallocating memory. Has benefit of higher level of control, but can result in errors such as memory leaks, buffer overflows, and null-pointer or array bounds errors.

# [September 2016] Managed Code
Code written in a language like C#, VB.NET, or Java which is executed in a virtual environment such as .NET or JVM which "simulates" a processor in software, and manages the resources (mostly memory allocation) via garbage collection and keeps references to objects opaque. Has benefit of reducing possibility of some errors, but gives up some control of memory in return.


# [September 2016] Assembly Code
Code written for an assembler to turn into byte-code (an assembler is not a compiler since transformation is 1-1, but the process is somewhat analagous). If unmanaged, results in machine code. If managed, results in spe ecial byte-code language such as Common Intermediate Language (CIL) in .NET, or Java byte-code in Java.