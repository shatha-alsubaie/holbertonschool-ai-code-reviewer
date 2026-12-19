# I asked an AI to review my printf. It got the hard part right and missed the crash.

**Author:** Shatha Alsubaie
**Published on LinkedIn:** https://www.linkedin.com/pulse/i-asked-ai-review-my-printf-got-hard-part-right-missed-alsubaie-8apzf/
**Codebase analyzed:** https://github.com/shatha-alsubaie/holbertonschool-printf

## 1. Introduction

At Holberton School, my teammate and I wrote `_printf`, a re-implementation of the C library's `printf`. It supports `%c`, `%s`, `%%`, `%d` and `%i`, uses only `write` for output, and compiles under `gcc -Wall -Werror -Wextra -pedantic -std=gnu89`. The codebase is small: about 160 lines across `_printf.c`, `print_functions.c` and `main.h`.

For this follow-up project I gave the entire codebase to an AI tool and asked it to act as a code reviewer. I did not ask it to fix anything. The goal was to measure how well an AI reasons about low-level C, and where it fails. I then checked every claim it made against the C standard and against real test runs.

## 2. Focus area

My focus is **variadic argument handling (`va_list`)**. In `printf`, the compiler has no idea how many arguments follow the format string or what types they are; our build even disables format warnings with `-Wno-format`. Every `va_arg` call is a run-time promise that the next argument has a specific type. Break that promise and the behaviour is undefined. Parsing and argument consumption must stay in perfect lockstep, and that makes this area both critical and easy to get subtly wrong.

## 3. AI prompt

This is the exact prompt I used, followed by the three source files:

```text
You are acting as a senior C code reviewer. Below is the complete source code of a student implementation of printf (_printf) written for the Holberton School printf project.

Project constraints: compiled with gcc -Wall -Werror -Wextra -pedantic -std=gnu89 -Wno-format; only write, malloc, free, va_start, va_end, va_copy and va_arg are allowed; Betty style, max 5 functions per file, no globals. Required conversion specifiers: %c, %s, %%, %d, %i. Flags, field width, precision, length modifiers and libc-style buffering are NOT required. For unspecified edge cases the behaviour should match the real printf.

Review the ENTIRE codebase and give feedback on:
1. Code structure and readability
2. Logical correctness (output and return value)
3. Memory safety and low-level concerns
4. Edge cases and undefined behavior
5. Efficiency and architectural decisions

Pay special attention to variadic argument handling: use of va_start, va_arg, va_end, how the va_list is shared between functions, argument types and promotions, and what happens to the argument sequence when the format string contains something unexpected.

Rules for your answer:
- Do NOT rewrite the code, do NOT give optimized versions, and do NOT provide fixed code.
- For each finding, cite the function and line, classify severity (critical / major / minor / style), and explain your reasoning.
- Say explicitly when you are unsure or when a claim depends on the platform or ABI.
```

## 4. Summary of AI feedback

The AI called the code clean and correct for the required specifiers. Its two top issues were: return values from `write` are ignored, so `_printf` can return a wrong count on error; and every character costs one `write` system call. On variadic handling it gave the code a clean bill of health: `va_start`/`va_end` are paired on every path, passing `va_list *` between functions is portable, `%c` correctly reads an `int`, `va_copy` is unnecessary, and unknown specifiers correctly do not consume an argument. It also flagged a duplicated folder in the repo and a few style points.

## 5. Critical evaluation

I sorted its 14 findings: 6 were correct and useful, 4 were superficial, 3 were incorrect or misleading, and 1 piece of advice would be unsafe if followed literally. It also missed 2 real issues.

**Correct, and verified.** The write-error bug is real. With stdout redirected to `/dev/full`, `_printf("abcd")` returns -4 and `_printf("%s", "abcd")` returns 4, even though nothing was written. Neither returns -1. Its `va_list` lifecycle analysis also matches the C standard: a pointer to a `va_list` can be shared between functions, while a by-value copy is left indeterminate in the caller.

**Wrong, in my focus area.** The AI said unknown specifiers not consuming an argument is "the right behaviour." That holds for nonsense like `%r`. But our dispatcher lumps every unsupported specifier together, including valid C ones the caller passes arguments for: `%ld`, `%u`, `%5d`. So the argument is never consumed, and every later specifier reads the wrong one. One test was enough:

```c
_printf("[%ld] [%d] [%s]\n", 1L, 2, "three");
```

Output: `[%ld] [1] [`, then a segfault. Valgrind shows `print_string` reading address `0x2`, which is the integer `2` being treated as a `char *`. One unsupported specifier turned a later, correct `%s` into a wild pointer dereference. The prompt specifically asked about "what happens to the argument sequence when the format string contains something unexpected," and the AI still missed it.

**Overconfident.** It said `INT_MIN` is handled safely because `print_int` widens to `long` before negating. That works on 64-bit Linux. On 32-bit systems or 64-bit Windows, `long` is 32 bits, and negating `INT_MIN` is signed overflow. I asked it to flag platform-dependent claims; it did not. Similarly, it called `%r` "correct" because it matches glibc, but the C standard says an invalid conversion specification is undefined behaviour. Matching one libc is not a guarantee.

**Superficial or misranked.** It rated the syscall-per-character design "major," though the spec says buffering is not required. Its buffer suggestion also ignored our early `return -1` on a trailing `%`. Implemented naively, a buffer would either drop text that glibc prints or add a new unchecked error path. Comments about magic numbers and extensibility were true but added nothing.

**Missed.** After the first failed `write`, `_printf` keeps writing the rest of the string. And `count` is an `int` that can overflow for output beyond `INT_MAX` characters, where glibc returns -1.

## 6. Reflection on AI as a reviewer

**Strengths.** The AI was fast, organised, and accurate on textbook rules: default argument promotions, `va_list` sharing, `va_start`/`va_end` pairing. It found the most important general bug and cited correct line numbers. As a checklist generator it was genuinely useful.

**Limitations.** It reasoned locally. It checked each function on its own and concluded each was fine, but the crash only appears when you follow one argument across two specifiers. It also confused "matches glibc on my machine" with "correct," and stated ABI-dependent facts as universal, even when told not to.

**Risks.** The dangerous output was not a hallucination; it was a confident "this is correct" in exactly the place I asked it to look hardest. A student who trusted that line would have shipped a crash. The AI also cannot run code, so every claim about behaviour is a prediction. Eleven lines of test code disproved one of its conclusions.

## 7. Conclusion

I would use an AI reviewer for systems code as a first pass: it is good at surfacing standard rules and obvious bugs quickly. I would not trust its verdicts of "safe" or "correct," especially for undefined behaviour, cross-function data flow and platform-dependent code. Those claims need a test, a sanitizer or a Valgrind run, and a human who knows the standard. Treat the AI as a fast junior reviewer: read everything it says, and believe nothing until you have checked it.
