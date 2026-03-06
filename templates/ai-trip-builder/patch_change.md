# Patch / change — scope-limited follow-up

Use this template when the user wants to change only specific parts of an existing app (UI, flow, or copy) without a full rebuild.

---

## Instruction

In **{{APP_OR_CONTEXT}}**, make the following change.

**Scope (change only these parts):** {{SCOPE}}

**New behaviour:** {{NEW_BEHAVIOUR}}

**Reuse (optional):** {{REUSE}}

**Do not change (optional):** {{DO_NOT_CHANGE}}

---

## Rules

- Change only the files or components in scope. Do not refactor unrelated code.
- Do not add new libraries unless the user explicitly allows.
- Reuse existing components and logic where indicated.
- Keep existing data model and persistence (localStorage keys, URL shape) unless the user explicitly asks to change them.
- Do not add new features or new views beyond what is requested.

---

## Output

- List the files/components you modified.
- Implement only the requested change; leave the rest of the app behaviour unchanged.
