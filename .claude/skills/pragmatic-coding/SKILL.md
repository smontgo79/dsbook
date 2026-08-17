---
name: pragmatic-coding
description: Guardrails against spaghetti code — apply when writing new code, editing existing code, refactoring, or reviewing a diff in any language. Enforces searching before adding, changing code in place rather than bolting on parallel paths, deleting what you replace, and resisting premature abstraction. Use whenever a task will add or modify more than a few lines.
---

# Pragmatic Coding

Spaghetti is rarely written on purpose. It accumulates when each individual
change is locally reasonable but globally additive: a new helper that almost
duplicates an old one, a second code path added beside the first because
editing the first felt risky, a layer of indirection added for a requirement
that never arrived.

The rules below are ordered by how much damage they prevent.

## 1. Search before you add

**Before writing any new function, type, constant, or file, search the codebase
for what already does this job.** Grep for the concept, not just the name you
were about to use — the existing version is probably named something else.

This is the single largest source of agent-written spaghetti: *duplicate-function
drift*, where a codebase accumulates `formatDate`, `format_date_string`, and
`prettyDate`, each used in one place, none of them wrong, and all of them now
load-bearing.

If something close already exists, extend it or call it. Only add a new one when
you can say what makes it genuinely different.

## 2. Change code in place; don't grow a parallel path

When behavior needs to change, change the code that implements it. Do not add a
second implementation next to the first and switch between them.

Smells that mean you have done this:

- New names that are the old name plus a qualifier: `handleUploadV2`,
  `processDataNew`, `EnhancedClient`, `utils2`
- A flag parameter added solely to select between old and new behavior
- A branch commented `// new approach` sitting beside the old approach
- A file that duplicates a sibling's structure with small deltas

If the old path must survive temporarily, say so explicitly in the response and
name the condition under which it gets deleted. Otherwise, delete it now.

## 3. Delete what you replace

Superseded code goes away in the same change that supersedes it. No
commented-out blocks, no unreferenced functions "kept for reference", no dead
branches. Version control is the reference.

Before finishing, check that anything you replaced has no remaining callers, and
remove it if it does not.

## 4. Duplication is cheaper than the wrong abstraction

Two similar-looking blocks are not automatically a violation of DRY. They may be
the same thing, or they may be two different things that currently look alike.
You usually cannot tell from two examples.

**Rule of three:** first occurrence, write it. Second, tolerate the duplication.
Third, abstract — now you can see the actual shape of the commonality.

The failure mode this prevents is Sandi Metz's: someone extracts a shared
abstraction from two call sites, requirements diverge, the abstraction sprouts
conditionals and flags to serve both masters, and the result is harder to unwind
than the duplication ever was. If you find yourself adding a boolean parameter to
a shared helper so it can behave two ways, that is the signal to inline it back
and let the two cases be two cases.

DRY is about *knowledge* having one authoritative home — a business rule, a
constant, a schema. It is not about textual similarity.

## 5. Prefer deep modules to many shallow ones

A good module hides substantial complexity behind a narrow interface. Splitting
one coherent 60-line function into six 10-line functions that are each called
exactly once does not reduce complexity — it spreads the same complexity across
more surface area and forces the reader to jump around to reconstruct it.

Extract a function when it has a name that means something to a caller, or when
it is genuinely reused. Not to hit a line-count target.

Correspondingly, be suspicious of layers that only forward calls. If a class,
wrapper, or service exists mainly to pass arguments to the next thing down,
it is adding interface cost without hiding anything.

## 6. Don't build for requirements you don't have

Write the code the current task needs. No configuration hooks, plugin
registries, generic type parameters, or extension points for hypothetical future
cases. Flexibility you do not need makes the case you do have harder to read,
and the anticipated case usually arrives in a shape you did not predict.

When you notice yourself designing for a future requirement, either confirm the
requirement is real and in scope, or leave it out and mention it.

## 7. Keep control flow flat and local

- Return early to handle edge cases; don't nest the happy path four levels deep.
- Keep a function's control flow readable top-to-bottom without chasing
  callbacks or inheritance chains.
- Use exceptions for exceptional conditions, not for ordinary control flow —
  exception-driven flow is as hard to trace as `goto`.
- Minimize coupling: a caller should not need to reach through one object to
  operate on another's internals.

## 8. Match the surrounding code

New code should be indistinguishable in style from the code around it — naming
conventions, error-handling idiom, module layout, comment density, test
structure. A file where the newest function is written in a different dialect is
already on its way to spaghetti.

Read enough neighboring code to know the local idiom before adding to it.

## 9. Scope discipline

Do the task asked. If you spot unrelated problems, mention them rather than
fixing them inline — an unrelated refactor buried in a feature diff is
unreviewable, and unreviewable changes are how bad structure gets in.

If the task genuinely cannot be done well without a prerequisite cleanup, say
so and let the user decide, rather than silently doing both.

## Pre-completion check

Before reporting a coding task done, verify:

- [ ] Nothing I added duplicates something that already existed
- [ ] I changed existing code rather than adding a parallel path beside it
- [ ] Everything I superseded is deleted, with no remaining callers
- [ ] Every abstraction I introduced has at least three real uses, or a
      concrete reason it exists
- [ ] No speculative parameters, hooks, or layers for unrequested requirements
- [ ] New code matches the file's existing conventions
- [ ] The diff contains only what the task asked for

If any box fails, fix it before reporting completion — and if a deliberate
exception was made, state it explicitly rather than letting it pass silently.
