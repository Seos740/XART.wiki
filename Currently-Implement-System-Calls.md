## syscall usage:

**_assembly_**

```asm
mov rax, 70      ; 70 = malloc
; argument order: rdi, rsi, rdx, r10, r8, r9
syscall
```

**_C_**

```C
void* malloc_sys(size_t size) {
    void* ptr;
    register long rax asm("rax") = 70;               // syscall number for malloc
    register long rdi asm("rdi") = (long)size;        // first argument: size

    asm volatile (
        "syscall"
        : "=a"(ptr)
        : "a"(rax), "D"(rdi)
        : "rcx", "r11", "memory"
    );

    return ptr;
}
```


Current system calls:

**70**
_malloc. RDI must be in pages._
**71**
_free. RDI = pid, RSI = pages to free_

Indev syscalls:

**1**
_fork. RDI must be # of threads._