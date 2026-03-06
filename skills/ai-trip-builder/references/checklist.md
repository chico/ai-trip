# Checklist — before you answer

Run through this before implementing or patching.

- [ ] **No new libraries** — Only use libs explicitly listed or approved in the spec.
- [ ] **No invented content** — Only visualise data from the user's input or the bundled sample.
- [ ] **No UX change not asked** — Same tab order, same dialogs, no extra widgets (e.g. no "Parsed Summary") unless requested.
- [ ] **No persistent API cache** — External API responses: in-memory/component state only unless spec says otherwise.
- [ ] **Secrets from env** — API keys in environment variables; document the variable name.
- [ ] **Friendly parse errors** — Line/section hints; no raw stack traces; no alert().
- [ ] **Optional sections** — App works when sections are missing; show warnings, don't crash.
- [ ] **Patch scope** — If patching: change only the listed parts; reuse existing; don't change data model or localStorage keys unless asked.
- [ ] **Integration** — If adding an API: env key, no persistent cache, credits, graceful failure; app usable without the service.
