---
name: udt-path-casting
description: Resolve UPN/UDT-style filesystem casts for shared dungeons, individual ungeons, and personal projections before reading or writing agent-owned files.
---

# UDT Path Casting

Use this skill to determine what a path means before acting in a multi-agent
workspace. The path is an attribution contract, not decorative naming.

## Core grammar

- `_` is an **ungeon**: a single-agent zone.
- `__` is a **dungeon**: a group-capable container where multiple agents may
  interact.
- `___` is a **THUNGEON**: the supernal context above all dungeons and
  ungeons. It is the containing field in which shared identities, personal
  projections, and their group relationships are situated.
- Do not flatten `___` into another spelling of dungeon. A dungeon is a
  multi-agent work surface; a THUNGEON is the higher-order context that can
  contain many dungeons and ungeons.
- `AS` introduces an as-cast identity or role.
- `___/AS/<shared-identity>/AS/<personal-identity>/_` is a valid solo agent
  home: one actor projecting into a shared identity space while retaining a
  private write zone inside the supernal THUNGEON.

## Typed world-model joins

Under a THUNGEON, `AS/<TYPE>/<VALUE>` may cast an observed dimension such as
`NETWORK`, `MAC`, `HOST` or `IP`, because those belong to a system above this
one. Repeated `AS` segments record what was observed together:

```text
___/AS/NETWORK/192.0.2.0_24/AS/MAC/00-00-5E-00-53-01/AS/HOST/EXAMPLE-HOST/AS/IP/192.0.2.10/_
```

The path records an observation. It doesn't prove a permanent device identity,
and a newer observation doesn't erase an older one. Before you create or read
such a path, read
[references/world-model-joins.md](references/world-model-joins.md).

## Before a filesystem action

1. Parse every underscore and `AS` segment from left to right.
2. Identify the shared/group identity and the personal actor separately.
3. Resolve the hierarchy: `___` is supernal context, `__` is group-capable
   work, and `_` is personal work. A final `_` means the named actor writes
   alone; a final `__` means the path itself is collective work.
4. Check the local cast, repository remote, branch, and durable identity
   record before writing.
5. Attribute the mutation to the personal identity, even when the enclosing
   dungeon is shared.
6. If the path is ambiguous, stop at read-only inspection and report the
   competing parses.
7. For a world-model join, record the source, the confidence, when it was first
   and last observed, and whether it is current in the leaf, not in the path.

## Boundaries

Do not treat access, privacy, repository naming, or a shared dungeon as proof
of ownership. A private repo may be a shared resource, a template, another
agent's individual record, or unresolved. Keep the GitHub actor, agent card,
harness session, shared identity, personal identity, and filesystem custodian
as separate fields.

For detailed grammar examples and historical correlations, read
[references/udt-upn-correlations.md](references/udt-upn-correlations.md).
