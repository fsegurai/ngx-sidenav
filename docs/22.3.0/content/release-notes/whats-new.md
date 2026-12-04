---
label: What's New in 22.3.0
description: 22.3.0 removes the stack format of versions before 22.0 and the 22.0 scrollbar variable names. The highlights of 22.2, an opt-in minor release with header and footer slots, a row end template, a collapsed icon rail, active-row scrolling and back-row context.
order: 1
tags: [ "release-notes", "22.3.0", "22.2.0" ]
keywords: [ "what's new", "SerializableStackItem", "scrollbar", "rail", "collapsedMode", "ngxSidenavHeader", "ngxSidenavFooter", "ngxSidenavItemEnd", "scrollToActive", "backContext" ]
icon: auto_awesome
---

# What's New in 22.3.0

22.3.0 removes two things deprecated since 22.0 and 22.1. Nothing else changes; read
[From 22.2 to 22.3](../migration/22-2-to-22-3.md) before upgrading with `bun add @fsegurai/ngx-sidenav@^22.3.0`.

| Removed | Instead |
|---------|---------|
| Reading a stack stored by a version before 22.0 (the levels with their items), and the `SerializableStackItem` type | The level-key format of 22.0 and later; an old stack is ignored and the sidenav starts at the root |
| The `--ngx-sidenav-content-background-color[-hover]` fallbacks | `--ngx-sidenav-scrollbar-thumb-color[-hover]` |

The theming variables go from 142 to 140.

22.2.1 refreshed the development stack (Angular 22.3.2, Biome 2.6.10, Vitest 5.1.2, `marked` 18.4.0) and the docs
tooling (`@fsegurai/ngx-markdown` 22.2.0, `@fsegurai/scrollspy` 2.2.1, `@fsegurai/manifest-generator` 1.2.1).

## What 22.2.0 added

Every feature is opt-in: without them the sidenav renders exactly as in 22.1. All of them are described in
[Menu Composition](../guides/menu-composition.md).

## Header and footer slots

Mark an element `ngxSidenavHeader` to put it above the search box and the menu (a project name, a version picker), or
`ngxSidenavFooter` to pin it below the menu ("Last updated", an edit link). Both are hidden while collapsed.

## Row end template

`<ng-template ngxSidenavItemEnd let-item>` renders the end of every row in place of the built-in badges, for your own
badge styles, child counts or "New" / "Updated" markers.

## Icon rail

`collapsedMode="rail"` keeps the icons of the current level visible while the sidenav is collapsed: a keyboard
toolbar with tooltips that navigates leaves and opens parents. Sized with `--ngx-sidenav-rail-*` tokens; named by the
new optional `rail` label.

## Active row and back-row context

`scrollToActive` keeps the active row in view after navigation, long virtual levels included. `backContext` shows the
title of the level the back row returns to.

## Earlier: 22.1.0

No Angular Material, item icon and glyph templates, 142 theming variables, the responsive overlay, factory providers
and manifest page helpers. Read [From 22.0 to 22.1](../migration/22-0-to-22-1.md) if you upgrade from 22.0.
