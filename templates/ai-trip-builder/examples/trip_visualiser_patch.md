# Example: Trip Visualiser — patch (patch_change)

This is a filled-in example of the **patch_change** template: a follow-up that changes only specific parts of the app.

---

In **Trip Visualiser**, make the following change.

**Scope (change only these parts):** New trip dialog and Share button behaviour.

**New behaviour:**
- In the New trip dialog: ensure parsing feedback is only a list of errors and warnings with line numbers / section hints. Do not show any “Parsed Summary” widget or similar.
- For the Share button: when the user clicks Share, copy the URL (with base64-encoded markdown) to the clipboard and show “Copied ✓” in green for 3 seconds, then revert the label. The button width must stay constant to avoid layout shift. Do not use alert().

**Reuse (optional):** Reuse the existing dialog layout and Share URL generation logic; only change the feedback UI and the Share button label/feedback behaviour.

**Do not change (optional):** Data model, localStorage keys, tab order, or other views.

---

## Rules

- Change only the files or components in scope. Do not refactor unrelated code.
- Do not add new libraries.
- Keep existing data model and persistence unchanged.
