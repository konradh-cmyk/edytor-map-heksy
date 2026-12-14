# Edytor map na heksach

Proste narzędzie w przeglądarce do planowania map do gry **talia-kart** (Godot).

## Jak otworzyć
- Online (GitHub Pages): https://konradh-cmyk.github.io/edytor-map-heksy/
- Lokalnie: pobierz `index.html` i otwórz go podwójnym kliknięciem.

## Co umie
- Siatka heksów: sześciokąt o dowolnym promieniu albo prostokąt.
- Typy pól: duża asteroida, mała asteroida, strefa kontroli, strefa wystawiania Niebieskiego i Czerwonego.
- Symetria środkowa, cofanie (Cmd+Z), zapisane mapy w przeglądarce, eksport i import JSON.
- Statek testowy: porównanie przodu na ścianę i na róg, strzał promieniami lub stożkiem, tryb „Widok” z cieniami asteroid, sektory trafień.

## Format JSON
```json
{"format": "talia-kart-map", "version": 1, "name": "...", "coords": "axial_pointy",
 "shape": {"type": "hex", "radius": 4},
 "cells": [{"q": 0, "r": 0, "type": "control_zone"}]}
```
Współrzędne osiowe jak w `HexGrid` w grze: `q` = `Vector2i.x`, `r` = `Vector2i.y`, heksy ostrym wierzchołkiem w górę. Puste pola nie są zapisywane.
