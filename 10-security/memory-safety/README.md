# Memory Safety: Buffer Overflows, Heap Bugs and Defences

Memory safety is the property that a program can only touch the memory it is supposed to touch. When it fails, one wrong byte can turn a small bug into a security hole. This topic explains the bug classes, the layers of defence and what a defender should do about them, using safe Python simulations in place of real software.

## Detailed lessons

- [Stack overflows and their defences](01-stack-overflows-and-defences.md): a simulated stack frame, bounds checks, canaries, non-executable memory, ASLR, and why a leak defeats them
- [Heap bugs, integer overflow and format strings](02-heap-bugs-and-integer-overflow.md): use-after-free, double free, heap overflow, a checking and a hardened allocator, integer wrap, format strings and off-by-one

The rest of this page is the concept overview and quick reference.

## 1. The concept: touching only your own memory

Picture a block of flats where every tenant has a key to their own flat. **Memory safety** means the building only lets you into your own flat, and only while you still live there. Two promises make that up:

- **Spatial safety**: you never go outside the bounds of the thing you were given. Breaking it gives a **buffer overflow** or an out-of-bounds read.
- **Temporal safety**: you never use something after its lifetime ended. Breaking it gives a **use-after-free** or **double free**.

Add a third family that is not about bounds but about arithmetic and templates: **integer overflow** (a size that wraps) and **format-string** bugs (data used as instructions). All of them end in the same place: the program reads or writes memory it should not.

## 2. Why memory-unsafe languages matter

**C and C++** give the programmer direct control of memory and trust them to use it correctly. An array does not know its own length, a pointer can outlive what it points to, and nothing checks either. That bargain gave us fast operating systems, browsers, databases and embedded software, and it is why those programs are full of memory-safety bugs.

Several large vendors and security teams have reported that a large share (often described as around half or more, depending on the product and year) of the serious vulnerabilities they patch are memory-safety bugs in C or C++. Treat any single percentage with care, because the numbers differ by vendor, product and counting method, but the direction is consistent, and it is why governments and vendors now publish roadmaps for moving to memory-safe languages.

## 3. Bounds are a property of the access, not of the memory

The smallest possible demonstration: two 8-byte objects side by side in one arena. A bounds-checked view refuses to leave its object; raw access to the arena does not care.

```python
arena = bytearray(b"AAAAAAAA" + b"role=usr")      # two 8-byte 'objects' side by side
view = memoryview(arena)[0:8]                      # a bounds-checked window on the first one
try:
    view[9] = ord("X")
except IndexError as e:
    print("checked:", e)
# checked: index out of bounds on dimension 1
print(arena.decode())
# AAAAAAAArole=usr
arena[9] = ord("X")                                # raw access to the whole arena: nothing stops this
print(arena.decode())
# AAAAAAAArXle=usr
```

The first write is stopped. The second landed in the neighbour and quietly changed `role=usr` to `rXle=usr`. In C every pointer is like the raw arena: the hardware is happy to write anywhere that is mapped. Safe languages put the checked view in front of every access.

## 4. The bug classes at a glance

| Bug | Everyday picture | What it breaks | What the attacker gains |
|-----|------------------|----------------|--------------------------|
| Stack buffer overflow | A document too big for its mailbox | Spatial safety | Overwrite saved values and the return address |
| Heap buffer overflow | Coat too big for its hook | Spatial safety | Corrupt a neighbouring object or allocator data |
| Out-of-bounds read | Reading the next mailbox | Spatial safety | Leak secrets, canaries, addresses |
| Use-after-free | Using a locker after returning the key | Temporal safety | Read or write the new owner's data |
| Double free | Returning the same key twice | Temporal safety | Two owners of one block |
| Integer overflow | Odometer rolling over | Arithmetic | A too-small allocation that is then overrun |
| Format string | Letting a caller pick the form letter | Data as instructions | Read or write memory |
| Type confusion | Reading a bank slip as a train ticket | Type safety | Overlapping fields give control of pointers |

These are explored with runnable simulations in the two lessons: [stack overflows](01-stack-overflows-and-defences.md) and [heap bugs](02-heap-bugs-and-integer-overflow.md).

## 5. How an overflow turns into control

A stack frame stores the buffer, some saved data and the **return address** next to each other. An overflow that runs upwards reaches the return address, and when the function returns the CPU goes where the attacker's bytes say. The simulations in lesson 1 show this with a function table instead of machine code. Modern attacks are more elaborate:

- With **non-executable memory**, attackers stop injecting code and **reuse** existing code, an approach called return-oriented programming: chaining short pieces of the program's own code that each end in a return. This page does not detail it and the lessons contain no working technique; what a defender needs is the idea that stopping injected code is not enough.
- With **ASLR**, they need an **information leak** to learn addresses. A leak is often an out-of-bounds read, which is another memory-safety bug.
- On the heap, **heap spraying** (filling much of the heap with copies of attacker data) raises the odds that a corrupted pointer lands on it, and **type confusion** makes the program read one kind of object as another.

The lesson for defenders: these techniques chain several bugs, so removing any one link (the leak, the overflow, the use-after-free) matters.

## 6. The defences, layered

| Layer | Examples | Effect |
|-------|----------|--------|
| Language | Rust, Go, Java, Python, C#, Swift | Removes whole bug classes by checking or by compile-time proof |
| Code | Bounds checks, size-aware APIs, overflow-checked arithmetic | Fixes the bug itself |
| Compiler | Stack canaries, control-flow integrity, fortified libraries | Detects or blocks exploitation steps |
| Allocator | Zero on free, quarantine, generation tags, guard pages | Turns heap misuse into errors or noise |
| OS and CPU | NX/W^X, ASLR, shadow stacks, pointer authentication where available | Raises the cost of the next step |
| Process | Sandboxing, least privilege, separate parser processes | Limits what a successful attack gains |
| Testing | Sanitisers, fuzzing, code review | Finds the bug before an attacker does |

Only the first two layers remove the bug. The rest are mitigations: valuable, but they leave the bug in place and can be bypassed by chaining a second bug.

## 7. Bug class to defence matrix

Which defence helps against which bug (fix = removes it, detect = catches it at run time, hinder = makes exploitation harder, none = does not apply):

| Bug class | Bounds checks / safe language | Canary | NX | ASLR | Checking or hardened allocator | Sanitiser in tests | Fuzzing |
|-----------|------------------------------|--------|----|------|-------------------------------|--------------------|---------|
| Stack overflow | fix | detect | hinder | hinder | none | detect | finds |
| Heap overflow | fix | none | hinder | hinder | detect (guard pages, red zones) | detect | finds |
| Use-after-free | fix (ownership or GC) | none | hinder | hinder | detect (quarantine, tags) | detect | finds |
| Double free | fix | none | none | none | detect | detect | finds |
| Integer overflow | fix (checked arithmetic) | none | none | none | none | detect (UBSan for signed) | finds |
| Format string | fix (data not template) | none | hinder | hinder | none | detect (compiler warnings) | finds |
| Information leak | fix | none | none | defeats it | none | detect | finds |

Read down a column to see what each defence is for; read across a row to see how many layers a single bug class needs. The pattern: the allocator and sanitisers cover temporal bugs, canaries cover only linear stack overflows, and nothing but careful arithmetic (or a safe language) covers integer overflow.

## 8. A tiny ladder of fixes

For any memory-safety bug the fix options are, from weakest to strongest:

1. **Mitigate**: make exploitation harder (canary, NX, ASLR). The bug remains.
2. **Contain**: run the code in a sandbox with few privileges. The bug remains but pays little.
3. **Detect**: sanitisers, checking allocators and assertions in testing. The bug is found, then fixed.
4. **Fix**: add the missing check, use safe string and container types, check arithmetic before multiplying.
5. **Eliminate the class**: write the component in a memory-safe language.

In practice teams use all five at once, because rewriting everything is rarely practical and fixing one bug does not find the next.

## 9. Reading a crash as a clue

Because overflows and use-after-free damage memory *quietly*, the first visible symptom is often far from the cause. Useful clues, in order of how much they tell you:

- A **sanitiser report** names the kind of bug (heap-buffer-overflow, use-after-free), the exact access and where the memory came from. This is the best case, and the reason to run tests under sanitisers.
- A **canary abort** says a linear overflow reached the frame of the function that is returning.
- A **crash at a strange address** (a value that looks like text, such as repeated `0x41`) says a return address or pointer was overwritten with input data.
- An **intermittent crash that moves around** often points to heap corruption or a use-after-free, where the damage is done long before it is noticed.

In every case, keep the input, shrink it, and add it to the tests (see [fuzzing](../fuzzing-and-memory-safe-languages/README.md)).

## 10. Where it appears in real systems

- **Parsers of untrusted input**: image, font, document, video and network protocol decoders, which receive attacker-chosen bytes and are often written in C or C++.
- **Operating-system kernels and drivers**, where a single bug has the highest privilege.
- **Browsers and language runtimes**, which are large C++ programs executing untrusted scripts.
- **Embedded devices and firmware**, which often lack ASLR and canaries entirely.
- **Native code inside "safe" languages**: Python extensions, database drivers and cryptography libraries (see the [second topic](../fuzzing-and-memory-safe-languages/README.md)).

## 11. Common mistakes

- Believing mitigations (canary, NX, ASLR) fix the bug. They hinder; the bug stays.
- Counting only crashes that "look exploitable". A crash from attacker input is a security finding until proven otherwise.
- Doing arithmetic on untrusted sizes before checking the result fits.
- Freeing a block and keeping a pointer to it, or freeing on two code paths.
- Leaking addresses or stack contents in logs and error messages.
- Fixing the single reported input and not the missing check behind it.
- Assuming a memory-safe language removes all security bugs: injection, authorisation and logic bugs remain.
- Testing only typical sizes, never the exact boundaries (7, 8 and 9 for an 8-byte buffer).

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What is memory safety? | The program only touches memory it owns and only while it is valid. |
| What are the two halves? | Spatial safety (stay in bounds) and temporal safety (no use after the lifetime ends). |
| What is a buffer overflow? | Writing more data than a fixed-size area holds, overwriting neighbours; caused by a missing size check. |
| What does a stack canary do? | Detects that a linear overflow changed the value before the saved data, so the function aborts before returning. |
| What do NX and ASLR do? | NX stops data pages from being executed; ASLR randomises addresses. Both raise cost without removing the bug. |
| What is a use-after-free? | Using a pointer after its memory was given back and possibly reused by someone else. |
| How does integer overflow become a buffer overflow? | A size wraps to a small number, a too-small block is allocated, and the real amount is then written. |
| Why is an information leak valuable? | It reveals a canary or an address, defeating canaries and ASLR. |
| What removes the whole bug class? | A memory-safe language (checks or compile-time ownership); unsafe code and native extensions remain. |
| Which tools find these bugs before attackers? | Sanitisers and fuzzing in testing (see [the next topic](../fuzzing-and-memory-safe-languages/README.md)). |

## Sources

- [CWE-676](https://cwe.mitre.org/data/definitions/676.html): strcpy and similar functions are restricted by some projects
- [Microsoft: /GS](https://learn.microsoft.com/en-us/cpp/build/reference/gs-buffer-security-check): stack check on by default
- [Chromium: memory safety](https://www.chromium.org/Home/chromium-security/memory-safety/): large share of serious bugs are memory-safety bugs
- [Android memory safety, 2024](https://security.googleblog.com/2024/09/eliminating-memory-safety-vulnerabilities-Android.html?m=1): vulnerability share and the move to safer languages
- [AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html): heap and stack error detection

Back to the [part overview](../README.md).
