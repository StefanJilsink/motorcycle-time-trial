# Credits

- De illustratie van het weblaadscherm is met ImageGen gemaakt op basis van
  een spelbeeld van Porto Lume.

- **Grasreferentie**: `output/concepts/achterhoek-grass-v1.png` is met
  ImageGen gemaakt op basis van het bestaande spelbeeld. De graspolletjes,
  bloemen en zaadpluimen zijn procedurele 3D-geometrie in `meadow_grass.gd`;
  het referentiebeeld is geen achtergrondvlak in het spel.

- **Low-poly lucht en bewegende wolken**: de bestaande afbeelding, sky-shader
  en materiaalinstellingen uit Car Sandbox (`assets/sky/kraaien24/`) zijn
  ongewijzigd gekopieerd. Alle benodigde bestanden staan lokaal in dit project.

- Motorvarianten, helm/pak, oefenterrein, rij-/valbesturing, HUD en extra
  rij-/stuur-/steunvoet-/valclips zijn binnen dit project gemaakt. De motor-
  en coureurconcepten en het HUD-concept zijn met ImageGen gegenereerd.
  De oorspronkelijke bewerkbare modellen en referenties zijn inbegrepen.
- **Barlow Condensed**, Jeremy Tribby / The Barlow Project Authors:
  https://github.com/google/fonts/tree/main/ofl/barlowcondensed.
  SIL Open Font License 1.1; zie `assets/fonts/barlow-condensed/OFL.txt`.
  De fontbestanden zijn ongewijzigd; de HUD past zelf de weergave aan.
- **Origineel Mixamo Xbot-skelet en vijf basisacties** zijn overgenomen uit
  de bestaande 3D Studio-rig `mixamo-xbot-v1`. Het bronbestand en de
  herkomstgegevens staan in `assets/rigs/mixamo-xbot-v1/`.
  De rig noemt als bron het three.js Xbot-voorbeeld:
  https://github.com/mrdoob/three.js/blob/master/examples/models/gltf/Xbot.glb.
  De behelmde coureur is eigen geometrie, gebonden aan dit skelet.

## Geluid

- De rijwind in de helm is een eigen stereolus van zes seconden, opgebouwd uit gefilterde ruis met `tools/generate_helmet_wind.py`.

- De drie motorlussen komen uit **BMW S1000RR – 2015 4-Stroke 999cc** van Dramatic Cat, onderdeel van de [Sonniss GameAudioGDC-bundel 2023](https://sonniss.com/gameaudiogdc/). Bron is de onboard-opname “Driving Sequence Turn On Start Long And Short Acceleration Gearshifts 02”, kanaal ENGINE (UsiPro). Fragmenten op 44–48 s, 112,1–115,5 s en 116,7–119,18 s zijn gefilterd, op een vast toerental gebracht en gemonteerd tot lussen. [Gebruikslicentie voor het spel](https://sonniss.com/gdc-bundle-license/).
- Het bandengeluid bij wielslip komt uit **Motorcycle Tire Burn Drive Away** van AshFox, een opname van een motorstuntshow. Een fragment van de burnout is naar mono omgezet, gefilterd en met een crossfade tot lus gemonteerd. [Freesound](https://freesound.org/people/AshFox/sounds/180671/) · [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).

## Landenvlaggen

De vlaggen op het wereldklassement komen uit [flag-icons 7.8.0](https://github.com/lipis/flag-icons).
De 4×3-vlaggen zijn gebundeld in één afbeelding voor Godot.

The MIT License (MIT)

Copyright (c) 2013 Panayiotis Lipiridis

Permission is hereby granted, free of charge, to any person obtaining a copy of
this software and associated documentation files (the "Software"), to deal in
the Software without restriction, including without limitation the rights to
use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies
of the Software, and to permit persons to whom the Software is furnished to do
so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
