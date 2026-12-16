# Angular HTML & View Guidelines

- **Syntax:** Always use Angular built-in control flow (`@if`, `@else`, `@for`, `@switch`) instead of legacy structural directives (`*ngIf`, `*ngFor`, `*ngSwitch`).
- **Loops:** Every `@for` block must include a unique `track` expression (e.g., `track item.id`).
- **Component Scope:** Keep edits strictly inside `.component.html` templates unless a TypeScript component class needs a missing signal, property, or import to compile.
- **Formatting & Accessibility:** Preserve existing indentation and ensure all interactive elements (`<button>`, `<a>`, `<input>`) keep valid `aria-*` labels and attributes.
- **Verification:** After modifying templates, run `ng build` to confirm zero template or binding errors.
