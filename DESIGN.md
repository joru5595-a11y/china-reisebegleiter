---
name: Reisebegleiter China
description: Ruhige Reise-App im Stil von iOS. Warmes Off-White, ein Lackrot als einzige Aktionsfarbe, je Stadt ein eigener Farbton. Große Uhrzeiten in gerundeter Schrift, chinesische Zeichen gut lesbar für Taxifahrer. Funktioniert offline.
colors:
  bg: "#F6F4F1"
  surface: "#FFFFFF"
  surface2: "#ECE8E3"
  text: "#1D1B19"
  text2: "#635C55"
  text3: "#736C65"
  accent: "#B5361F"
  accent-soft: "#F6E3DE"
  on-accent: "#FFFFFF"
  ok: "#1F7A3C"
  ok-soft: "#E0F1E5"
  warn: "#B36A08"
  warn-soft: "#FBEBD2"
  city-peking: { tint: "#F3DEDA", ink: "#8E2A1C" }
  city-xian: { tint: "#F2E4D3", ink: "#8A4F1E" }
  city-chengdu: { tint: "#DDEBE2", ink: "#2D6547" }
  city-chongqing: { tint: "#DCE3EE", ink: "#2F4B72" }
dark:
  bg: "#0C0B0B"
  surface: "#1B1A19"
  surface2: "#2A2826"
  text: "#F4F1ED"
  text2: "#A59E96"
  text3: "#8C857D"
  accent: "#EC6A52"
  ok: "#4CCB72"
  warn: "#F0AE45"
typography:
  ui: '-apple-system, "SF Pro Text", system-ui'
  numbers: 'ui-rounded, "SF Pro Rounded"'
  chinese: '"PingFang SC", "Hiragino Sans GB", "Noto Sans SC"'
  scale: [11, 13, 14, 15, 16, 17, 21, 28, 40]
radius: { card: 24, wallet: 20, inner: 14, chip: 999 }
---

# Reisebegleiter China

## Grundidee

Die App wird unterwegs benutzt: im Taxi, am Bahnsteig, mit kalten Fingern. Deshalb gilt Klarheit vor Ausdruck. Die Gestaltung folgt den iOS-Konventionen (Tab-Leiste unten, große Titel, gruppierte Listen), damit niemand etwas lernen muss.

## Farbe

- **Lackrot** (`accent`) ist die einzige Aktionsfarbe: Hauptknöpfe, aktiver Tab, der laufende Programmpunkt. Weiche Knöpfe nutzen `accent-soft` mit rotem Text.
- **Stadtfarben** färben den Tageskopf (Fläche `tint`, Schrift `ink`), dazu groß und blass das chinesische Zeichen der Stadt.
- **Grün** steht nur für „online“ und „erledigt“, **Orange** nur für Hinweise.
- Alle Texte erreichen mindestens 4,5:1 Kontrast, auch `text3` auf der Tab-Leiste. Vergangene Programmpunkte werden über `text3` zurückgenommen, nicht über Transparenz.

## Schrift

- Uhrzeiten, Countdowns und Buchungscodes in der gerundeten Ziffernschrift mit `tabular-nums`, damit Spalten sauber stehen.
- Chinesische Adressen immer in `chinese`, groß genug, um das Handy dem Fahrer zu zeigen.
- Abschnittsüberschriften: 13 px, Großbuchstaben, leicht gesperrt, `text2`.
- Kleinste Schrift: 11 px (Tab-Beschriftung).

## Flächen

- Karten auf `surface` mit 24 px Radius, Wallet-Karten 20 px, innere Felder 14 px, Chips voll gerundet.
- Keine verschachtelten Karten mit eigenem Schatten. Tiefe entsteht über den Wechsel `bg`, `surface`, `surface2`.
- Tab-Leiste und Kopf mit Milchglas (`backdrop-filter`).

## Text

- Deutsch, kurz, ohne Ausrufezeichen und ohne Gedankenstriche. Zeitspannen mit „bis“.
- Knöpfe benennen die Handlung: „Route“, „Fahrer zeigen“, „DiDi-Name“.
