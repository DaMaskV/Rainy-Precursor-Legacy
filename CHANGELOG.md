# Changelog

## 1.4.1 (2026-11-29)

- Fixed rain disappearing during outdoor cinematics across supported regions.
- Added weather support to Precursor Basin.
- Added rain to the final boss arena.

## 1.4.0 (2026-11-22)

- Added rainfall to Fire Canyon.
- Rain now continues during supported outdoor cinematics in Forbidden Jungle.
- Added a **Fog: On / Off** setting for supported outdoor areas. On keeps the familiar rainy atmosphere; Off reduces fog while retaining natural distant haze.
- Rebalanced rainfall intensity across weather modes.
- Recolored select flowers to better match the darker ground textures.
- Recolored Forbidden Jungle rocks to improve contrast and visual consistency.

Existing weather modes, controls, and saved preferences remain available.

## 1.3.0 (2026-11-12)

### Added and improved
- Added Beach Fog setting with Permanent and Dynamic options.
- Dynamic fog now adjusts with weather conditions instead of remaining permanently heavy during rain.
- Endless Storm sky has been darkened so it better fits the stormy vibe and is visibly different from the Rain one.
- Added Dry Storm as a fourth weather mode, with the storm atmosphere and lightning/thunder where supported but without rainfall.
- Added Rainy Weather menu strings for 21 additional languages; 23 configured language slots are now populated.
- Added L3 + R3 + Down for Dry Storm, alongside the existing Left, Up and Right shortcuts.

### Compatibility and verification
- Preserved backward compatibility with existing R1 weather preferences.
- Tested clean and legacy profile behavior, including independent Beach Fog settings and persistence across restarts.
- Compiled 23 language text archives; native-speaker proofreading and complete language-layout verification remain open.
- Existing known limitations from v1.2.0 remain.

## 1.2.0 (2026-11-05)

### Added
- Rock Village is the sixth weather-enhanced region, joining the shared weather timeline.
- Rock Village supports Endless Rain, Dynamic Weather and Endless Storm with the existing controller shortcuts and persistent settings.
- The intense storm atmosphere blends Rock Village's native fog toward the existing Boggy Swamp storm fog settings.

### Preserved
- Rock Village's original level-specific lighting, lightning, thunder and other scripted mood behavior.
- Boggy Swamp's native rainfall and storm behavior; Lost Precursor City remains outside the rain-enabled regions.
- Existing weather behavior and menu settings in the five previously supported regions.

### Notes
- Built and tested in an isolated OpenGOAL installation. Rock Village weather modes, travel to Boggy Swamp and back, and exclusion of Lost Precursor City were checked in gameplay.
- Previous known limitations, including some indoor rain at certain positions/camera angles and Geyser Rock's limited storm effects, remain.

## 1.1.0 (2026-11-04)

**Complete overhaul** of the original weather system. This stable release promotes the verified 1.1.0 preview with no gameplay-code changes.

### Added
- Three selectable modes: Endless Rain, Dynamic Weather and Endless Storm.
- Dynamic cycles with clear skies, cloud buildup, rain, optional thunderstorms and gradual clearing.
- Instant mode shortcuts: L3 + R3 + Left (Rain), Up (Dynamic), Right (Storm).
- Rainy Weather settings menu with randomized clear-sky durations: 30-60S, 2-5M and 5-10M.
- Persistent preferences and one synchronized weather timeline across five areas.
- Balanced dynamic-weather probabilities: 70% rain, with a 50% storm chance conditional on rain.

### Improved
- Indoor rain handling, reducing rain effects inside structures.
- Area-specific weather behavior across Geyser Rock, Sandover Village, Sentinel Beach, Forbidden Jungle and Misty Island.

### Known limitations
- Some rain may still appear inside structures at certain spots or camera angles.
- Geyser Rock does not have the full lightning and thunder effects.

## 1.1.0-preview.1 (2026-11-04)

Initial public preview of the weather-system overhaul described above.

## 1.0.0

Original rain and storm effects.
