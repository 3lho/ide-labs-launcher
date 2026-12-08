# IDE Labs Launcher — Product Direction

> **Product decision:** Lawnchair-style home screen first, Kvaesitso capabilities as supporting tools, Liquid Glass visual identity.
> **Repository:** https://github.com/3lho/ide-labs-launcher

## 1. Product definition

IDE Labs Launcher is a full Android home-screen replacement. The default experience is a conventional, highly configurable launcher rather than a search-first launcher.

The product combines the familiar desktop model associated with Lawnchair (multiple home pages, configurable grid, dock, folders, widgets, app drawer, icon packs and gestures), useful Kvaesitso capabilities as secondary experiences (fast app/action search and quick access to launcher actions), and an original IDE Labs visual system based on Liquid Glass (translucent layered surfaces, restrained blur, soft borders, depth and fluid motion).

Do not reproduce either project's branding or present the result as an official Lawnchair/Kvaesitso build. Preserve applicable upstream license and attribution requirements.

## 2. Navigation model

### Home (default)
- Traditional multi-page home screen.
- Configurable rows, columns, icon size, labels and page count.
- User-positionable app shortcuts, folders and Android widgets.
- Configurable dock with optional search shortcut.
- Wallpaper remains the visual foundation; glass surfaces must not obscure icons or widget content.
- Edit mode for moving, resizing and removing items.

### App drawer
- Full installed-app list with alphabetic scrolling.
- Search field, favorites and optional categories.
- Hide-app controls and icon-pack support.
- Consistent glass surfaces without sacrificing readability.

### Search (secondary)
- Open from a configurable gesture, dock shortcut or app-drawer field.
- Search apps first, then supported launcher actions and configured providers.
- Retain useful Kvaesitso-style quick actions and searchable integrations where they fit.
- Search must never replace the default home screen.

### Settings and customization
- Dedicated sections for Home screen, Dock, App drawer, Gestures, Appearance, Search and Backup.
- Live preview for grid, icon size, blur and surface opacity.
- Reset-to-default and export/import where supported by the existing backup architecture.

## 3. Liquid Glass design system

### Visual principles
- Translucent panels with subtle tonal tint.
- Thin, low-contrast edge highlights and soft elevation.
- Background blur only behind selected surfaces, never across the whole screen.
- Clear hierarchy: icons and text remain crisp; glass is a container, not decoration.
- Smooth but short transitions for opening the drawer, search, folders and edit mode.
- Light and dark appearances, with wallpaper-aware tinting where practical.

### Performance and accessibility
- Blur is adaptive and may be reduced or disabled on low-memory devices, during battery saver, or when frame performance drops.
- Provide a no-blur fallback that retains opacity, borders and depth cues.
- Respect system animation scale, font scale, contrast and reduced-motion preferences.
- Avoid continuous expensive blur recomposition and unnecessary background work.
- Do not require root, Shizuku or special privileges for core launcher functions.

### Existing dependency opportunity
The repository's version catalog already declares Compose and Haze (haze-core / haze-blur). Audit the existing integration and version compatibility before adding another blur library. Reuse existing dependencies when suitable.

## 4. Existing repository architecture to preserve

The current Gradle settings include these relevant modules:
- :app:app and :app:ui for application entry points and UI.
- :core:preferences for persisted launcher preferences.
- :data:themes, :data:widgets, :data:applications and :data:appshortcuts for existing data/domain integrations.
- :services:icons, :services:search, :services:favorites, :services:widgets and :services:backup for launcher capabilities.
- :core:profiles for profile-related functionality.

Before implementation, map the actual screen composables, state holders, navigation, widget host and preference models. Extend existing abstractions instead of building parallel systems or replacing working launcher infrastructure.

## 5. Implementation sequence

### Phase 0 — Baseline audit
- Build the current main branch and record the baseline.
- Map home screen, app drawer, widgets, folders, gestures, search, themes and preferences.
- Identify existing tests and current regressions.
- Confirm supported Android API levels and launcher/role behavior.

### Phase 1 — Lawnchair-style home experience
- Make the traditional multi-page desktop the default route.
- Verify drag-and-drop, folders, widgets, dock and grid configuration.
- Add a clear desktop edit mode.
- Keep existing Kvaesitso search accessible as a secondary destination.

### Phase 2 — Liquid Glass foundation
- Introduce centralized surface tokens: tint, opacity, blur radius, border, elevation and corner shape.
- Implement reusable glass surfaces in the existing UI layer.
- Add adaptive blur and a visually consistent no-blur fallback.
- Apply the system first to dock, search surface, folders and drawer containers.

### Phase 3 — App drawer and search
- Polish app drawer navigation and customization.
- Integrate search as a secondary overlay or destination.
- Preserve existing search providers/actions and avoid duplicating indexing services.

### Phase 4 — Personalization
- Expose appearance controls and live preview.
- Add per-surface blur/opacity controls and global performance mode.
- Preserve preferences through app updates and backup/restore.

### Phase 5 — Quality and release
- Test widgets, folders, gestures, rotation, process recreation and launcher default-role behavior.
- Test on Android 15 and lower-memory hardware.
- Check accessibility, battery use and scrolling smoothness.
- Produce a debug APK first; only publish a release after a successful build and manual device validation.

## 6. Acceptance criteria

- First launch opens a usable traditional home screen, not a search page.
- Multiple desktop pages, dock, folders and Android widgets work.
- App drawer remains discoverable and configurable.
- Search is accessible without taking over the home-screen model.
- Glass styling is consistent, readable and adjustable.
- Disabling blur does not break layout or reduce legibility.
- Core features work without root or Shizuku.
- Existing Kvaesitso capabilities are preserved unless a documented replacement is implemented.
- CI/build/tests pass before claiming a feature is complete.

## 7. Working rules

1. Inspect the relevant source before editing; do not guess file paths or replace large modules blindly.
2. Make small, reviewable commits grouped by phase.
3. Keep upstream history and license notices intact.
4. Do not claim an APK, test pass or feature exists unless it was actually built and verified.
5. Prefer incremental adaptation over a ground-up rewrite.

**Product tagline:** IDE Labs Launcher — Your space, your flow.