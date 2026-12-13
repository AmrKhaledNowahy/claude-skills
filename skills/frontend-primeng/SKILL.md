---
name: frontend-primeng
description: Angular 17+ and PrimeNG patterns - p-table lazy loading, p-popover, p-message, portal component styling, i18n keys, template escaping. Use when editing Angular templates, PrimeNG components or translation files.
---

# Frontend Patterns (Angular and PrimeNG)

## Disclaimers and notices
- Use `p-message` with severity info and the info-circle icon for disclaimers; match the project's existing style first.
- For hover-revealed details use `p-popover` (not `pTooltip`). `pTooltip` is fine only for short single-line hints.

## Translation keys
- Keep i18n values plain text: no inline style attributes, no HTML in JSON strings.
- Split content into semantic keys and compose structure in the HTML template.

## Angular 17+ templates
- A literal at-sign in an Angular 17+ template must be written as its HTML entity (decimal code 64), because the symbol starts a control-flow block. In JSON translation values it stays a plain at-sign.

## PrimeNG p-message
Content is a flex row by default. For multi-line content, give the message a custom class and style its text part with a flex column and items aligned to the start (use the deep-style selector from the component stylesheet).

## Portal components (Popover, Dialog, Toast)
They render under the body element, so component deep styles do not reach them. Set `styleClass` and put the override in the shared global stylesheet, targeting the class directly (for example the custom class plus the popover class). For rounded corners also set overflow hidden, otherwise content is not clipped.

## Preferred p-popover pattern
Show on hover, keep open so users can interact, close on outside click:
- The trigger element calls show on mouse enter and toggle on click, passing the event.
- The popover has a template reference name and a `styleClass`.
- Do NOT hide on mouse leave. The default `dismissable` handles outside click.

## p-table lazy loading: no duplicate API calls
Golden rule: lazy mode on plus the `onLazyLoad` handler is the single source of truth for loading.

Never alongside `onLazyLoad`:
- an `onPage` handler (double call)
- a bound `first` input (the table's change hook emits `onLazyLoad` when `first` changes in lazy mode)
- setting `first` to 0 through a ViewChild table reference (triggers that hook, a second `onLazyLoad`)

Correct template: lazy true, `onLazyLoad` bound to the load method, rows, totalRecords, paginator true, rowsPerPageOptions 5, 10, 20. No `first` input, no `onPage`, no ViewChild table reference.

Search: use a Subject with `debounceTime(300)`, not a call per keystroke. In init, subscribe to the debounced stream, store the value in the filter, and call the load method with first 0 and the current rows. The input handler pushes the input's value into the Subject. Add `switchMap` after the debounce for race-sensitive APIs.

Signal-based refresh without firing on init: convert the refresh signal with `toObservable`, apply `skip(1)`, and in the subscription call the load method with first 0 and the current rows.

effect(): never call the load method unguarded (it fires on init and on every change). Use `toObservable` on the signal with `skip(1)` and subscribe to call the load method.

Responsibility map:
| Trigger | Handler |
|---|---|
| Initial load, page or rows change | `onLazyLoad` only |
| Search input | `Subject` + `debounceTime(300)` |
| Filter reset or apply | direct load call |
| Post-mutation refresh | signal + `toObservable` + `skip(1)` |
