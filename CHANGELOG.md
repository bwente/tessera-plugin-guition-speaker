# Changelog

## 0.2.1
- The plugin uses only Tessera's plugin API, so a release of Tessera does not break its build.
- The sound the app plays with an alert and a doorbell's chime no longer play on this speaker, and an alarm no longer
  plays louder than the speaker's volume: the plugin API has no way to do that yet. Sounds of plugins play as before.
- The README has a picture of the pads to bridge on the board.

## 0.2.0
- The sound the app plays with an alert, a doorbell's chime and an alarm louder than the screen's volume now play on
  this speaker: the plugin binds them as a board with a speaker does.
- The bus runs at 16 kHz: the app's sounds are 16 kHz, and the RGB panel keeps more PSRAM bandwidth.
- The log says whether the bus started.
- The README says how to try the speaker safely.
- The plugin has a new maintainer and a new address: github.com/bwente/tessera-plugin-guition-speaker.

## 0.1.0 - 2026-11-14
- First version: the Guition 4-inch's speaker output as the screen's speaker, with a volume and a test chime.
