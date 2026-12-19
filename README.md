<p align="center">
<a href="https://teamvanilla.dev/libraries/vanhooks.html"><img src="banner.png" alt="VanHooks: function hooking and instrumentation for C++23" width="100%"></a>
</p>

<p align="center">
<a href="https://teamvanilla.dev/libraries/vanhooks.html"><img src="https://img.shields.io/badge/Product_page-12382B?style=for-the-badge&amp;logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iIzNERTM5QSIgZmlsbC1ydWxlPSJldmVub2RkIj48cGF0aCBkPSJNMTUgMS41YTIuOSAyLjkgMCAwIDEgMS40IDUuNHY4LjZhNi43IDYuNyAwIDAgMS0xMy40IDBWMTFsNS4yIDQuNkg1LjlhMy44IDMuOCAwIDAgMCA3LjYtLjFWNi45QTIuOSAyLjkgMCAwIDEgMTUgMS41em0wIDEuOWExIDEgMCAxIDAgMCAyIDEgMSAwIDAgMCAwLTJ6Ii8%2BPC9zdmc%2B" alt="Product page"></a>
<a href="VanHooks_Functions_Guide.md"><img src="https://img.shields.io/badge/Functions_guide-12382B?style=for-the-badge&amp;logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iIzNERTM5QSIgZmlsbC1ydWxlPSJldmVub2RkIj48cGF0aCBkPSJNNiAxLjhoOC4yTDIwIDcuNnYxMy4xYTEuNSAxLjUgMCAwIDEtMS41IDEuNUg2YTEuNSAxLjUgMCAwIDEtMS41LTEuNVYzLjNBMS41IDEuNSAwIDAgMSA2IDEuOHpNMTMuMiAzLjZ2NWg1ek03LjggMTEuNXYxLjhoOC44di0xLjh6bTAgNHYxLjhoOC44di0xLjh6Ii8%2BPC9zdmc%2B" alt="Functions guide"></a>
<a href="https://discord.gg/SjUA2rJz4c"><img src="https://img.shields.io/badge/Discord-12382B?style=for-the-badge&amp;logo=discord&amp;logoColor=3DE39A" alt="Discord"></a>
</p>

# VanHooks

VanHooks is a C++23 function-hooking and process-instrumentation library for Windows, Linux and macOS, on
x86, x64 and ARM64. It installs hooks through one API that returns `std::expected`, and every hook removes
itself when its handle goes out of scope. It is built for reverse engineers, mod and tooling authors,
middleware developers and security researchers.

It ships as prebuilt static libraries and public headers. Its disassembler is
[Halo](https://github.com/TsyVM/Halo), TeamVanilla's own, and it is built in, so there is no separate dependency.

## Quick start

```cpp
#include <vh/vh.vh>

// Intercept and call the original.
static int (*orig)(int, int) = nullptr;
int detour(int a, int b) { return orig(a, b); }

auto r = vh::hook(&target_fn, &detour, &orig);
if (!r) {
    printf("hook failed: %s\n", vh::error_to_string(r.error()).data());
}
// The hook is live. It removes itself when r goes out of scope.
```

Hook a system function by name, without taking its address yourself:

```cpp
static decltype(&MessageBoxW) orig_mbw = nullptr;

BOOL WINAPI hk_mbw(HWND h, LPCWSTR text, LPCWSTR cap, UINT type) {
    return orig_mbw(h, L"[intercepted]", cap, type);
}

auto r = vh::hook("user32", "MessageBoxW", &hk_mbw, &orig_mbw);
```

## Hooks

Each creation function returns `Result<Hook>`. The `Hook` restores the target when it is destroyed;
`disable()`, `enable()` and `remove()` control it explicitly, and `valid()`, `enabled()` and `tag()` read
its state.

| Function | What it patches |
| --- | --- |
| `vh::inline_hook` | The function's first bytes with a jump (5 bytes on x86 and x64, 16 on ARM64), plus a trampoline to the original |
| `vh::iat_hook`, `vh::iat_hook_all` | An Import Address Table entry in one module, or in every loaded module |
| `vh::plt_hook` | The Procedure Linkage Table (Linux) or lazy pointer (macOS) |
| `vh::vtable_hook` | One slot in a C++ virtual function table |
| `vh::mid_hook` | A point inside a function: it reads and may change register state, then lets execution continue |

`vh::hook(...)` chooses inline or by-name for the common cases. Under those five calls the engine has 17
hook kinds in `HookKind`: call-site, trampoline, IAT, PLT, GOT, VTable, mid, hardware breakpoint, page
guard, instrumentation callback, delayed IAT, software breakpoint, EAT, syscall, TLS callback, exception
and thread-local.

### Groups, chaining and the registry

```cpp
// A Group enables, disables or removes many hooks in one thread-suspension window.
auto grp = vh::group("RenderHooks");
grp.add(vh::vtable_hook(vtbl, 8,  (void*)&hk_Present))
   .add(vh::vtable_hook(vtbl, 16, (void*)&hk_Reset));
grp.enable();
grp.at("DXGI.Present").disable();     // find one by tag

// Chaining puts a second detour in front of an existing hook; remove in reverse order.
auto base = vh::inline_hook(&fn, &detour1, &orig1).value();
auto link = base.chain(&detour2, &chain_orig).value();
link.remove();
base.remove();
```

`vh::HookRegistry::global()` is a process-wide owner of named groups, so several DLLs in one process can
register independently and a single `remove_all()` cleans up all of them.

### The engine

The `engine` API adds conditional hooks (a predicate decides whether a hook fires), atomic detour swap
(`swap_detour`, no remove-and-add gap), per-hook statistics (call count and timing, lock-free), type-safe
hooks (`hook_typed`, compile-time signature matching), and lazy, function-exit and priority hooks. It also
carries the cross-platform mechanisms: dyld interpose and Mach-O import on macOS, hardware breakpoints on
Linux and macOS, relay, copy-on-write, signal, exception-port and JIT hooks. Surfaces for RISC-V and
FreeBSD are declared and return `Error::Unsupported` until their backends are written.

## Injection

Include `<vh/inject/inject.vh>` for the four core methods, or `<vh/inject/inject_unified.vh>` for the full
catalogue of 33.

```cpp
#include <vh/inject/inject.vh>

auto inj = vh::inject(pid, "C:\\payloads\\research.dll");   // DLL ejects when inj is destroyed

auto mm  = vh::inject_from_memory(pid, pe_bytes,
             { .method = vh::InjectMethod::ManualMap, .tag = "research" });
```

| Core method | Module list | Remote thread |
| --- | --- | --- |
| `LoadLibrary` | Visible | Yes |
| `ManualMap` | Hidden | Yes (shellcode) |
| `ThreadHijack` | Visible | No |
| `ApcQueue` | Visible | No, fires on the next alertable wait |

The unified catalogue adds 29 more, grouped by family: process-birth (early-bird APC, herpaderping,
ghosting, doppelgänging), modern remote-thread, modern APC, callback-hijack, window-message, process
manipulation (hollowing, pool party, section mapping), the POSIX and Android methods (ptrace,
`process_vm_writev`, `LD_PRELOAD`, `/proc/mem`, `task_for_pid`, dyld insert), and enhanced reflective and
manual-map variants. On Windows the injection paths call NT syscalls through ntdll gadget addresses rather
than the Win32 wrappers, and shellcode pages are allocated read-write and then flipped to execute rather
than as read-write-execute.

## Stealth and hardening

The `vh::vigil` namespace holds optional modules for keeping a hook in place and out of sight of integrity
scanners: polymorphic trampolines, encrypted engine state, tamper detection, automatic re-hooking, NTDLL
unhooking, a direct and indirect syscall gate (Hell's Gate, Halo's Gate and Tartarus fallbacks),
shadow-page integrity, CFG and XFG handling, ETW-TI filtering, and the Linux set (native syscall stubs,
`/proc/maps` scrubbing, ptrace hardening, `link_map` unlinking, seccomp awareness, ELF `.text` integrity).
Include only what you use.

## Also in the library

Beyond hooking and injection, the headers expose subsystems documented in full in the Functions Guide:

| Area | Contents |
| --- | --- |
| Analysis | ELF and Mach-O parsers, control-flow graphs, binary diffing, a pattern scanner, string and RTTI recovery, function detection |
| Tracing | Structured JSON, binary and collapsed-stack traces, filtering, a remote viewer, an ETW provider, flame-graph and IDA/Ghidra export |
| Network | Winsock hooks, packet interception, TLS and DNS fingerprinting, certificate-pin detection, traffic replay |
| Performance | Micro-benchmarks for the core operations, memory footprints, arena allocators for trampoline stubs |
| Testing and fuzzing | A built-in test suite with stress tests, and a fuzzing harness over the disassembler, loaders and scanners |
| SDK and docs | SDK sync and version checks, minimal-build profiles, C, Python, Rust and C# binding generation, generated API docs |

## Install

| Target | Library |
| --- | --- |
| Windows x64 | `lib/win-x64/Release/vanhooks.lib`, `lib/win-x64/Debug/vanhooks.lib` |
| Windows x86 | `lib/win-x86/Release/vanhooks.lib`, `lib/win-x86/Debug/vanhooks.lib` |

The files are 25 to 66 MB each. You need a C++23 compiler: MSVC 19.38 (Visual Studio 2022 17.8) or later on Windows.

With CMake:

```cmake
add_library(VanHooks::vanhooks STATIC IMPORTED)
set_target_properties(VanHooks::vanhooks PROPERTIES
    IMPORTED_LOCATION_RELEASE "${CMAKE_CURRENT_SOURCE_DIR}/lib/win-x64/Release/vanhooks.lib"
    IMPORTED_LOCATION_DEBUG   "${CMAKE_CURRENT_SOURCE_DIR}/lib/win-x64/Debug/vanhooks.lib"
    INTERFACE_INCLUDE_DIRECTORIES "${CMAKE_CURRENT_SOURCE_DIR}/include")
target_link_libraries(my_target PRIVATE VanHooks::vanhooks)
```

The libraries use the static CRT, so your target must use `/MT` (Release) or `/MTd` (Debug), or the link
fails with `LNK2038`. ARM64 and the POSIX targets are built from source; `lib/README.md` has the steps.

## Platform support

| Platform | x86 | x64 | ARM64 |
| --- | --- | --- | --- |
| Windows | Prebuilt | Prebuilt | From source |
| Linux | — | From source | From source |
| macOS | — | From source | From source |

## Errors

Every call returns `vh::Result<T>`, which is `std::expected<T, vh::Error>`. Nothing is thrown, there is no
global error state, and the success path has no overhead. Chain with `.and_then()` and
`.transform_error()`; `vh::error_to_string()` names a code. The full code list is in the Functions Guide.

## Scope and responsible use

VanHooks is an instrumentation library for software you are allowed to modify: your own programs, research
targets, authorised engagements, and games whose terms permit it. It includes techniques that defeat
integrity and anti-tamper checks, which exist for reverse-engineering and security research. Using them
against a service without permission may break its terms or the law. That choice, and its consequences,
rest with you.

## Documentation

- [VanHooks_Functions_Guide.md](VanHooks_Functions_Guide.md): every function, configuration field and
  error code, including the injection API and the stealth helpers.
- [lib/README.md](lib/README.md): the library matrix, MSVC project setup, and building for ARM64 and POSIX.

## Licence

The headers and prebuilt libraries are MIT. See [LICENSE](LICENSE). The full source is available under a
separate commercial licence; contact [TeamVanilla](https://teamvanilla.dev/about.html) or ask on
[Discord](https://discord.gg/SjUA2rJz4c). The library files in `lib/` are the 2026-11-03
build, which still contains Zydis; Zydis keeps its own MIT licence.
