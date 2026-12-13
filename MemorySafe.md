[C](C)

[Fil-C](Fil-C)

[Rust](Rust)

## Memory safe C and C++, checked at compile time

- https://safe-c-project.github.io 
- https://news.ycombinator.com/item?id=50873078

## Valen's Memory Safety: A New Kind of Borrow Checking

- https://verdagon.dev/blog/valen-group-borrowing
- https://news.ycombinator.com/item?id=50042362

## Memory-Safe WebP Decoding

- https://halide.cx/blog/wpd/
- https://news.ycombinator.com/item?id=49941641

## Rethinking Database Programming

- https://acadia.engineering/blog/rethinking-database-programming
- https://news.ycombinator.com/item?id=49342530

## Preemption is GC for memory reordering (2019)

- https://pvk.ca/Blog/2019/01/09/preemption-is-gc-for-memory-reordering/
- https://news.ycombinator.com/item?id=48831814

## Improving C# Memory Safety

- https://devblogs.microsoft.com/dotnet/improving-csharp-memory-safety/
- https://news.ycombinator.com/item?id=48225782

## Integer Overflow Checking Cost

- https://danluu.com/integer-overflow/
- https://news.ycombinator.com/item?id=47956671

## RustCC: Bringing Rust-Style Safety to C++17 via Policy Enforcement

- https://github.com/yunquleonliu/RustCC-Profiler/blob/main/Rust_Cpp_Manifesto.md
- https://news.ycombinator.com/item?id=47459804

## Memory-safety exploits account for 70 percent of vulnerabilities

- https://spectrum.ieee.org/ai-code-rust-great-refactor
- https://news.ycombinator.com/item?id=46810958

## DARPA: TRACTOR

- https://www.darpa.mil/news/2024/memory-safety-vulnerabilities
- https://sam.gov/opp/1e45d648886b4e9ca91890285af77eb7/view

## Understanding Memory Management, Part 7: Advanced Garbage Collection

- https://educatedguesswork.org/posts/memory-management-7/
- https://news.ycombinator.com/item?id=44703530

## There is no memory safety without thread safety

- https://www.ralfj.de/blog/2025/07/24/memory-safety.html
- https://news.ycombinator.com/item?id=44672003

## Evaluating the Effectiveness of Memory Safety Sanitizers

- https://www.computer.org/csdl/proceedings-article/sp/2025/223600a088/21TfesaEHTy
- https://news.ycombinator.com/item?id=44491545

## C89

- C89 can compile to 30+ CPU/OS
  - https://github.com/xet7/darkesthour
  - Binaries: https://github.com/xet7/darkesthour/tree/main/Original
  - Dependencies: https://github.com/xet7/darkesthour/blob/main/Source/deps.sh
  - Compile menu https://github.com/xet7/darkesthour/blob/main/Source/menu.sh
  - C source code https://github.com/xet7/darkesthour/blob/main/Source/darkest-hour.c
- There are many ways to make C89 code memory safe
  - https://github.com/xet7/darkesthour/blob/main/TODO.md

## Rust

- C2Rust
  - https://c2rust.com
  - https://github.com/immunant/c2rust
- Let's be real about dependencies
  - https://wiki.alopex.li/LetsBeRealAboutDependencies
  - https://news.ycombinator.com/item?id=43934343
- Massive Memory Leaks in System76's Cosmic Desktop (Written in "Memory Safe" Rust)
  - https://www.youtube.com/watch?v=PG0wRb7eYms
- Rust dependencies have a lot of unnecessary code
  - https://news.ycombinator.com/item?id=43935067

## s390x

- Related: https://github.com/wekan/wekan/wiki/s390x
- Supports s390x
  - C89
  - V, but does not support as many platforms as C89
    - https://github.com/vlang/v/issues/18737
  - Node.js Javascript Engine https://nodejs.org/dist/latest/
  - Ruby on Rails https://github.com/wekan/weror
  - Gambas Basic https://github.com/wekan/hx/tree/main/prototypes/ui/gambas
  - Ada Gnat
  - Python https://py4web.com
- Does not support s390x
  - Deno Javascript Engine https://github.com/denoland/deno/issues/20212
  - Bun Javascript Engins https://github.com/oven-sh/bun/issues/2632
  - FreePascal/Lazarus

## Amiga

- Supports Amiga: AmigaOS 1.-x3.x 680x0, AmigaOS 4.1 PPC, MorphOS PPC, AROS x86
  - C89
  - FreePascal: https://github.com/wekan/wami
  - Lua, also used as Lua CGI at https://openwrt.org and https://github.com/wekan/wekanstudio
  - Rexx
