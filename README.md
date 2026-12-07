# Advent of Code 2026

Meine Lösungen für [Advent of Code 2026](https://adventofcode.com/2026), geschrieben in Rust. Das Projekt ist für die 24 Tage vom 1. bis 24. Dezember vorbereitet.

## Voraussetzungen

- Rust stable (Edition 2024)

## Ausführen

Lege den persönlichen Input für den gewünschten Tag unter `inputs/dayNN.txt` ab und starte zum Beispiel Tag 4 mit:

```sh
cargo run -- 4
```

Das Programm gibt die verfügbaren Antworten aus. Alternativ kann der Input-Pfad explizit angegeben werden:

```sh
cargo run -- 4 path/to/input.txt
```

Die persönlichen Input-Dateien unter `inputs/` werden nicht versioniert.

## Lösungen ergänzen

Für jeden Tag gibt es ein Modul `src/dayNN.rs`; die Tagesauswahl befindet sich in `src/lib.rs`. Noch nicht bearbeitete Tage enthalten Platzhalter. Tag 1, Tag 2 und Tag 3 lösen beide Teile; Tag 4 löst Teil 1. Die Module enthalten Tests mit Beispielen aus den Aufgabenstellungen. Beim Lösen weiterer Tage sollten deren Beispiele ebenfalls als Tests ergänzt werden.

## CI

GitHub Actions prüft bei Pushes auf `main`, Pull Requests und manuellem Start Formatierung, Clippy und `cargo test` für alle Targets und Features. Die Tests in den Tagesmodulen können die Beispiel-Eingaben und -Ergebnisse der jeweiligen Aufgaben abdecken.

Lokal ausführen:

```sh
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-targets --all-features
```
