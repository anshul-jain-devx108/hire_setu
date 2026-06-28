# Engineering Principles

These are the rules every spec and every line of code in HireSetu respects. They exist so the system stays clean as it grows — adding the 10th portal should feel as easy as adding the 1st.

No hard numbers. Use judgment. The goal is code that's easy to read, easy to change, and easy to test.

---

## 1. SOLID, Plainly Stated

- **Single Responsibility** — Each module, class, and function has one reason to exist. If you can't describe it in one sentence without using "and", split it.
- **Open/Closed** — Add behavior by adding new files (a new adapter, a new use case), not by editing existing ones.
- **Liskov** — All implementations of a port behave the same from the outside. Swapping `NaukriAdapter` for `LinkedInAdapter` must not surprise the caller.
- **Interface Segregation** — Small, focused ports. Don't make a caller depend on methods it doesn't use.
- **Dependency Inversion** — High-level code (domain, use cases) depends on abstractions (ports), never on concrete adapters.

---

## 2. Keep Files Small Enough to Hold in Your Head

A file should fit on a screen or two. If you scroll forever to understand what a file does, the file is doing too much.

**Signals a file has grown too large:**
- You scroll to navigate inside it
- It has multiple unrelated classes or functions
- You can't summarize its purpose in one sentence
- New contributors avoid touching it because it's intimidating

**What to do when a file gets too big:**
- Extract the cohesive part into its own file
- Split a "manager" or "service" class into smaller collaborators
- Move helpers near what uses them, not into a generic `utils.py`

**Same for functions and classes** — if you need to scroll inside a function, it's doing more than one thing. Extract.

---

## 3. Clean Code, In Practice

- **Names carry the meaning.** A well-named function needs no comment. `generate_job_description()` beats `process()` with a docstring.
- **Comments explain *why*, not *what*.** The code already says what.
- **Functions do one thing.** If you find an "and" in the function name, split it.
- **No deep nesting.** Early returns and guard clauses over pyramids of `if`/`else`.
- **Type hints everywhere.** They're documentation that the compiler checks.
- **No dead code, no commented-out blocks.** Git remembers; the codebase shouldn't.

---

## 4. Configuration Lives in One Place

Anything that might be tweaked — URLs, timeouts, retry counts, feature toggles, API keys, prompt templates, rate limits — belongs in `config/`. Never hardcoded inside a function.

**Three layers, clear precedence:**
```
code defaults  →  config/*.yaml  →  environment variables (wins)
```

- **Code defaults** — sensible fallback so the app boots without any config
- **YAML files** — the readable, version-controlled configuration
- **Environment variables** — secrets and per-environment overrides

**Rule of thumb:** if you're about to type a literal value (a number, URL, model name, threshold) ask yourself *"would anyone ever want to change this?"* If yes, it goes in config.

**Secrets are env vars only.** Never commit API keys, even to private repos.

---

## 5. Architecture Boundaries Are Non-Negotiable

These four rules protect everything else:

1. **Domain depends on nothing external.** No imports of `requests`, `sqlalchemy`, `telegram`, framework code, or even our own `infrastructure/` and `interfaces/`.
2. **Use cases depend on ports, not adapters.** A use case never imports a concrete portal or channel — only the interface.
3. **Adapters implement ports.** They translate between the outside world and our domain. They don't make business decisions.
4. **Wiring happens in one place.** Concrete classes are connected to ports in the composition root (`core/di.py`). Nowhere else.

If you find yourself wanting to break one of these, stop and ask — usually the design needs a small change, not the rule.

---

## 6. One Concept Per File

- A file is named after what it contains. `telegram.py` contains the Telegram adapter, nothing else.
- No "utility" files that become dumping grounds. Utilities live near the code that uses them.
- `__init__.py` exposes the package's public surface, that's all.

---

## 7. Code You Don't Have to Read Twice

- **No magic.** No decorators hiding behavior, no metaclasses without a strong reason, no implicit globals.
- **No clever one-liners** that take a paragraph to explain.
- **No premature abstraction.** Three similar lines is better than a too-flexible base class. Wait for the third real case before extracting.
- **No half-finished code.** Ship a smaller working piece, not a sprawling unfinished one.

---

## 8. Errors Are Explicit

- Raise typed exceptions for things callers might want to handle.
- Let unexpected exceptions propagate — don't swallow them with bare `except`.
- Returning `None` to mean "failed" hides bugs. Either return a real result or raise.
- Log at the right level: `debug` for traces, `info` for normal flow, `warning` for handled issues, `error` for things humans should see.

---

## 9. Tests Mirror the Code

- Test layout mirrors source layout.
- **Domain tests** are pure, fast, no mocks needed.
- **Use case tests** use fake ports (in-memory implementations) — no DB, no network.
- **Adapter tests** test against real or recorded external services.
- A test that's hard to write is usually pointing at a design problem in the code under test.

---

## 10. The Two Questions to Ask Before Writing Code

1. **Where does this belong?** (which layer, which file, behind which port)
2. **What changes if requirements shift?** (does the right thing stay in one place, or do edits ripple?)

If a future change ripples across many files, the design is wrong. Adjust the design before you write more.

---

## The Spirit

> **Write code as if the next person to read it is a tired teammate at 11pm trying to fix a production bug.**

If they can find the right file quickly, read it without scrolling much, and change it without breaking other things — you've done it right.
