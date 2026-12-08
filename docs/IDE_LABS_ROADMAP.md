# IDE Labs Launcher Roadmap

## Goal

Turn this Kvaesitso fork into an Android launcher with a distinct IDE Labs identity while preserving the reliability and useful capabilities of the upstream project.

## Phase 0: audit and independent build

- [ ] Map the app entry points and the UI, theme, widget, and preferences modules.
- [ ] Verify debug/release build variants and the F-Droid flavor.
- [ ] Choose a distinct application ID before publishing so IDE Labs builds can coexist with Kvaesitso.
- [ ] Preserve copyright notices and comply with GPL-3.0-or-later; retain Apache-2.0 notices for the applicable modules.

## Phase 1: IDE Labs visual identity

- [ ] Build a Material 3 Expressive design system with coherent colors, typography, shapes, and controls.
- [ ] Add a restrained Liquid Glass-inspired surface language: translucent layers, controlled blur, depth, and an opaque fallback for performance and accessibility.
- [ ] Redesign the home surface, search, app drawer, cards, widgets, settings, and dialogs as one consistent system.
- [ ] Add light/dark themes, configurable accent colors, and icon sizing.
- [ ] Create original app icon, splash screen, and brand assets.

## Phase 2: home-screen customization

- [ ] Visual home editor for grid, spacing, dock, and gestures.
- [ ] Configurable gestures by action and screen area.
- [ ] More flexible folders and collections.
- [ ] Home profiles (work, study, personal) with quick switching.
- [ ] Live preview in the customization panel.
- [ ] Backup and restore of settings and layout.

## Phase 3: productivity

- [ ] Configurable unified search with filters and quick actions.
- [ ] Better widget resizing and organization.
- [ ] Quick-access panel for Android-permitted device actions.
- [ ] Shortcuts for apps, contacts, websites, and files.
- [ ] Optional, fully disableable feed.

## Phase 4: performance, privacy, and quality

- [ ] Measure cold start, memory use, idle battery use, and scrolling smoothness on entry-level devices.
- [ ] Avoid expensive blur and animations when device performance requires it.
- [ ] Clear controls for permissions, local data, and external services.
- [ ] Test across supported Android versions and screen sizes.
- [ ] CI builds for debug APK and automated tests before releases.

## Acceptance criteria

- IDE Labs builds install alongside the original Kvaesitso.
- Existing widgets, search, accessibility, gestures, and backups keep working.
- Changes land as small, buildable branches or pull requests.
- New features can be disabled when appropriate.

## Implementation rule

Start with an architecture and build audit. Do not replace major parts of the launcher engine or change package identifiers until dependencies, app links, and update behavior are understood.
