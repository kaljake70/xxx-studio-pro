# Changelog

**English** | [한국어](CHANGELOG.ko.md)

## 1.1.36 (2026-12-17)

The first public release. One installer adds xXx Studio, Capture, Viewer, Sticker, Background Remover and Quick Editor. PromptDeck can be selected under Custom installation.

### New

- **Color tools**: Pick multiple colors from the screen, extract a palette from an image, and build gradients and color harmonies. Includes a contrast checker, color vision deficiency preview, pinned favorite colors, and export to several formats.
- **Screen ruler**: Resize it and rotate it freely around its center. Change the background opacity and theme, and switch to a protractor.
- **Color picker and magnifier**: Pick the exact pixel color on a zoomed grid and copy it as HEX, RGB, HSL or HSV.
- **Global shortcuts**: Assign your own shortcuts to app actions such as starting and stopping recording, uploading the last capture, and switching themes.
- **Screen recording**: Redesigned recording window, progress indicator and interval capture screen.
- **Capture editor**: New speech bubble annotation (multiple tails, curved tails) and image insert annotation.
- **Edge toolbar**: Every button now has an easy-to-read, detailed tooltip.
- **Dashboard and settings**: Browse capture history with large previews and an image viewer window.

### Fixed

- Fixed an issue where the screen could stop redrawing after using the magnifier for a long time.
- Fixed the crosshair info box leaving trails behind the cursor.
- Fixed encoding stalling or not finishing cleanly during long recordings.
- The toolbar stays clickable while the color pick result window is open.
- Shortcuts work right after opening the ruler.
- Pinned color swatches no longer move off screen.
- Fixed text and icons being cut off in the settings window at 125% and 150% display scaling.
- Fixed parts of the settings window keeping the old colors when switching between light and dark themes.
- Fixed Viewer generating the same preview image twice.
