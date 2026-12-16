# HW01 — Cross-Compiled C Application and Shared Library

---

## 1. Toolchain

| Item | Value |
|---|---|
| Development host | `Ubuntu 24.04, x86_64` |
| Toolchain | Bootlin `aarch64--glibc--stable-2024.05-1` (glibc) |
| Compiler version | `aarch64-linux-gcc.br_real (Buildroot 2021.11-12449-g1bef613319) 13.3.0` |
| Prefix (`CROSS_COMPILE`) | `aarch64-linux-` |
| Target | AArch64 Linux (Raspberry Pi 3B+, 64-bit userspace, glibc) |

The toolchain is not on `PATH` by default, so its `bin` directory is added first:

```bash
export PATH=$HOME/yocto-introduction-course/aarch64--glibc--stable-2024.05-1/bin:$PATH
export CROSS_COMPILE=aarch64-linux-
```

---

## 2. Project layout

```text
01-toolchain/
├── Makefile
├── main.c        # includes message.h, calls print_message() once, returns 0
├── message.c     # print_message(): prints "Hello from a shared library!" + newline to stdout
├── message.h     # void print_message(void);
└── notes.md
```

`message.c` is never compiled into `hello`; the executable reaches `print_message()` only through `libmessage.so`.

---

## 3. Build

### Makefile summary

- `CROSS_COMPILE ?= aarch64-linux-` and `CC := $(CROSS_COMPILE)gcc`: the prefix can be overridden from the environment or command line.
- `message.o` is compiled with `-fPIC`.
- `libmessage.so` is linked with `-shared -Wl,-soname,libmessage.so`.
- `hello` is linked against the library by name: `-L. -lmessage -Wl,-rpath,'$$ORIGIN'` (`$$` escapes `$` for `make`, the single quotes stop the shell from expanding `$ORIGIN`).
- `hello` depends on `libmessage.so`, and both objects depend on `message.h`, so a header change rebuilds both.
- `make clean` removes `hello`, `libmessage.so`, `main.o` and `message.o`.
- Recipes are not hidden with `@`, so all compiler and linker commands appear in `build.log`.
- Flags: `-O2 -g -Wall -Wextra -Wpedantic`.

### Build command (clean build + log)

```bash
cd 01-toolchain
export PATH=$HOME/yocto-introduction-course/aarch64--glibc--stable-2024.05-1/bin:$PATH
export CROSS_COMPILE=aarch64-linux-

{
    printf 'CROSS_COMPILE=%s\n' "$CROSS_COMPILE"
    "${CROSS_COMPILE}gcc" --version &&
    make clean &&
    make
} 2>&1 | tee build.log
build_status=${PIPESTATUS[0]}
printf 'Build exit status: %d\n' "$build_status" | tee -a build.log
```

`build.log` is submitted unedited. Last line: `Build exit status: 0`

---

## 4. Architecture check (`file`)

```text
$ file hello libmessage.so
hello:         ELF 64-bit LSB pie executable, ARM aarch64, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux-aarch64.so.1, for GNU/Linux 3.7.0, with debug_info, not stripped
libmessage.so: ELF 64-bit LSB shared object, ARM aarch64, version 1 (SYSV), dynamically linked, with debug_info, not stripped
```

Both files are identified as `ARM aarch64`, so they were built for the target, not for x86_64.

---

## 5. Dynamic linkage inspection (`readelf`)

### 5.1 Dependency of `hello` on the library (`NEEDED`)

```text
$ ${CROSS_COMPILE}readelf -d hello

Dynamic section at offset 0xd70 contains 30 entries:
  Tag        Type                         Name/Value
 0x0000000000000001 (NEEDED)             Shared library: [libmessage.so]
 0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
 0x000000000000000f (RPATH)              Library rpath: [$ORIGIN]
 0x000000000000000c (INIT)               0x5f8
 0x000000000000000d (FINI)               0x7d4
 0x0000000000000019 (INIT_ARRAY)         0x1d60
 0x000000000000001b (INIT_ARRAYSZ)       8 (bytes)
 0x000000000000001a (FINI_ARRAY)         0x1d68
 0x000000000000001c (FINI_ARRAYSZ)       8 (bytes)
 0x0000000000000004 (HASH)               0x278
 0x000000006ffffef5 (GNU_HASH)           0x2b8
 0x0000000000000005 (STRTAB)             0x3c8
 0x0000000000000006 (SYMTAB)             0x2d8
 0x000000000000000a (STRSZ)              177 (bytes)
 0x000000000000000b (SYMENT)             24 (bytes)
 0x0000000000000015 (DEBUG)              0x0
 0x0000000000000003 (PLTGOT)             0x1f90
 0x0000000000000002 (PLTRELSZ)           120 (bytes)
 0x0000000000000014 (PLTREL)             RELA
 0x0000000000000017 (JMPREL)             0x580
 0x0000000000000007 (RELA)               0x4c0
 0x0000000000000008 (RELASZ)             192 (bytes)
 0x0000000000000009 (RELAENT)            24 (bytes)
 0x0000000000000018 (BIND_NOW)           
 0x000000006ffffffb (FLAGS_1)            Flags: NOW PIE
 0x000000006ffffffe (VERNEED)            0x490
 0x000000006fffffff (VERNEEDNUM)         1
 0x000000006ffffff0 (VERSYM)             0x47a
 0x000000006ffffff9 (RELACOUNT)          4
 0x0000000000000000 (NULL)               0x0

$ ${CROSS_COMPILE}readelf -d libmessage.so

Dynamic section at offset 0xda8 contains 28 entries:
  Tag        Type                         Name/Value
 0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
 0x000000000000000e (SONAME)             Library soname: [libmessage.so]
 0x000000000000000c (INIT)               0x478
 0x000000000000000d (FINI)               0x5dc
 0x0000000000000019 (INIT_ARRAY)         0x1d98
 0x000000000000001b (INIT_ARRAYSZ)       8 (bytes)
 0x000000000000001a (FINI_ARRAY)         0x1da0
 0x000000000000001c (FINI_ARRAYSZ)       8 (bytes)
 0x0000000000000004 (HASH)               0x190
 0x000000006ffffef5 (GNU_HASH)           0x1c8
 0x0000000000000005 (STRTAB)             0x2c8
 0x0000000000000006 (SYMTAB)             0x1f0
 0x000000000000000a (STRSZ)              139 (bytes)
 0x000000000000000b (SYMENT)             24 (bytes)
 0x0000000000000003 (PLTGOT)             0x1fa8
 0x0000000000000002 (PLTRELSZ)           72 (bytes)
 0x0000000000000014 (PLTREL)             RELA
 0x0000000000000017 (JMPREL)             0x430
 0x0000000000000007 (RELA)               0x388
 0x0000000000000008 (RELASZ)             168 (bytes)
 0x0000000000000009 (RELAENT)            24 (bytes)
 0x0000000000000018 (BIND_NOW)           
 0x000000006ffffffb (FLAGS_1)            Flags: NOW
 0x000000006ffffffe (VERNEED)            0x368
 0x000000006fffffff (VERNEEDNUM)         1
 0x000000006ffffff0 (VERSYM)             0x354
 0x000000006ffffff9 (RELACOUNT)          3
 0x0000000000000000 (NULL)               0x0
```

The `NEEDED [libmessage.so]` entry in `hello` records the dependency. The name comes from the library's `SONAME`, set with `-Wl,-soname,libmessage.so`.

### 5.2 Where is `print_message` undefined, and where is it defined?

```text
$ ${CROSS_COMPILE}readelf --dyn-syms -W hello | grep print_message
     6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message

$ ${CROSS_COMPILE}readelf --dyn-syms -W libmessage.so | grep print_message
     8: 00000000000005d0    12 FUNC    GLOBAL DEFAULT   11 print_message
```

- In `hello`, `Ndx = UND`: undefined, resolved by the dynamic linker at runtime.
- In `libmessage.so`, `Ndx` is a section number (`.text`): defined and exported.

### 5.3 Which library supplies the C output routine?

```text
$ ${CROSS_COMPILE}readelf --dyn-syms -W libmessage.so | grep -E 'puts|printf'
     6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND puts@GLIBC_2.17 (2)
```

The output routine is undefined in `libmessage.so` and comes from glibc, `libc.so.6` (the library's own `NEEDED` entry). Note: GCC usually replaces a `printf()` call with a constant string ending in `\n` and no format specifiers with `puts()`, so `puts` may appear even though the code calls `printf`. Here readelf shows puts@GLIBC_2.17.

### 5.4 How will the runtime loader find `libmessage.so`?

```text
$ ${CROSS_COMPILE}readelf -d hello | grep -E 'RPATH|RUNPATH'
 0x000000000000000f (RPATH)              Library rpath: [$ORIGIN]

$ ${CROSS_COMPILE}readelf -l hello | grep interpreter
      [Requesting program interpreter: /lib/ld-linux-aarch64.so.1]
```

**Choice: an `$ORIGIN`-based runtime search path.**

- `hello` is linked with `-Wl,-rpath,'$ORIGIN'`. At runtime the dynamic loader `/lib/ld-linux-aarch64.so.1` expands `$ORIGIN` to the directory that contains `hello`.
- So `hello` and `libmessage.so` work from any directory as long as they are copied together; no absolute host path is stored in the binary.
- I preferred this to `LD_LIBRARY_PATH` because it needs no environment setup on the target and the setting is visible in the ELF file itself.
- Depending on the linker's defaults, the tag is the older `DT_RPATH` or the newer `DT_RUNPATH`; both support `$ORIGIN`. Here readelf shows DT_RPATH.
- Build time and runtime are separate: `-L. -lmessage` tells the linker where to find the library during the build; the `RPATH`/`RUNPATH` entry tells the loader where to look when the program starts.

---

## 6. Questions (❓)

### Which compiler option produces position-independent code, and why is it used for shared-library objects?

`-fPIC`. A shared library is mapped at an address that is not known at build time and can differ in every process. With `-fPIC`, code reaches global data and external functions through the GOT (Global Offset Table) and PLT (Procedure Linkage Table) instead of absolute addresses. So:

- the library can be loaded at any address,
- the loader does not have to patch the code (no text relocations), so the code pages stay read-only and can be shared by every process that uses the library.

(`-fpic` is a smaller variant with a limited GOT size; `-fPIC` is always safe.)

### Why does successfully compiling on your Linux PC not imply that the resulting program can run on that PC?

The cross-compiler *runs* on the x86_64 host but *generates* AArch64 code. The ELF header records the target machine (`readelf -h hello` shows `Machine: AArch64`), and an x86_64 CPU cannot execute those instructions. The binary also asks for the AArch64 loader `/lib/ld-linux-aarch64.so.1` and an AArch64 `libc.so.6`, which the host does not have. Running it on the host gives "cannot execute binary file: Exec format error".

---

## 7. Problems encountered and solutions

| Problem | Cause | Solution |
|---|---|---|
| `./hello` gives `cannot execute binary file: Exec format error` on the host | The binary was built for AArch64, so the x86_64 host CPU cannot execute it | Copied `hello` and `libmessage.so` to the Raspberry Pi and ran it there |
| `error while loading shared libraries: libmessage.so: cannot open shared object file` on the RPi | The dynamic loader could not find the library in its search path | Linked with `-Wl,-rpath,'$$ORIGIN'` and placed `libmessage.so` next to `hello` |
| `aarch64-linux-gcc: command not found` | The Bootlin toolchain `bin/` directory was not on `PATH` | Added it with `export PATH=$HOME/yocto-introduction-course/aarch64--glibc--stable-2024.05-1/bin:$PATH` |
| `relocation R_AARCH64_... can not be used when making a shared object; recompile with -fPIC` | `message.o` was compiled without position-independent code | Added `-fPIC` when compiling `message.o` |

---

## 8. Verification commands (ordered, for automated checking)

Run non-interactively from the project directory:

```bash
cd 01-toolchain
export PATH=$HOME/yocto-introduction-course/aarch64--glibc--stable-2024.05-1/bin:$PATH
export CROSS_COMPILE=aarch64-linux-
make clean
make
file hello libmessage.so
"${CROSS_COMPILE}readelf" -h hello libmessage.so
"${CROSS_COMPILE}readelf" -d hello
"${CROSS_COMPILE}readelf" -d libmessage.so
"${CROSS_COMPILE}readelf" -l hello
"${CROSS_COMPILE}readelf" --dyn-syms -W hello
"${CROSS_COMPILE}readelf" --dyn-syms -W libmessage.so
```

> If the toolchain will live somewhere else on the grading machine, adjust the `PATH` line. The assignment asks for this list as a separate plain-text file too (e.g. `commands.txt`).

---

## 9. Optional: run on ARM64 hardware

```bash
# On the host
ssh fevz10@192.168.111.11 'mkdir -p ~/hw01'
scp hello libmessage.so fevz10@192.168.111.11:~/hw01/
# Then, connect to the target on SSH
ssh fevz10@192.168.111.11
# On the target
cd ~/hw01
./hello
```

Output:

```text
Hello from a shared library!
```
