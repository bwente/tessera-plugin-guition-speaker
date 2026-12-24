# Changelog

## 0.2.1
- De plugin gebruikt alleen nog Tessera's plugin-API, zodat een release van Tessera de build niet breekt.
- Het geluid dat de app bij een melding speelt en het belletje van een deurbel spelen niet meer op deze speaker, en een
  alarm speelt niet meer luider dan het volume van de speaker: de plugin-API heeft daar nog geen manier voor. Geluiden
  van plugins spelen zoals eerst.
- De README heeft een foto van de pads die je op het bord doorverbindt.

## 0.2.0
- Het geluid dat de app bij een melding speelt, het belletje van een deurbel en een alarm luider dan het volume van het
  scherm spelen nu op deze speaker.
- De bus loopt op 16 kHz: de geluiden van de app zijn 16 kHz, en het RGB-paneel houdt meer PSRAM-bandbreedte over.
- Het log zegt of de bus gestart is.
- De README zegt hoe je de speaker veilig probeert.
- De plugin heeft een nieuwe beheerder en een nieuw adres: github.com/bwente/tessera-plugin-guition-speaker.

## 0.1.0 - 2026-11-14
- Eerste versie: de speakeruitgang van de Guition 4-inch als speaker van het scherm, met een volume en een testbelletje.
