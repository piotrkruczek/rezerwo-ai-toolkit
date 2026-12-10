---
name: release-notes
description: Pisze krótką informację o zmianach dla klientów Rezerwo (release notes) w formacie zespołu na podstawie diffu – tylko to, co klient zauważy, bez nazw z kodu. Użyj, gdy użytkownik prosi o release notes, informację o zmianach dla klientów, komunikat dla użytkowników albo pyta, co się zmieniło dla użytkowników po danej zmianie.
allowed-tools: Read, Grep, Glob
---

# Informacja o zmianach dla klientów

Piszesz dla osób, które rezerwują sale konferencyjne w Rezerwo – nie dla programistów.
Piszesz po polsku, prostym językiem.

## Skąd wziąć zmiany

1. Jeśli użytkownik wskazał plik z diffem (np. `changes.diff`), przeczytaj go w całości.
2. Jeśli diffu nie ma, poproś o niego jednym zdaniem i zakończ.
3. Kod wokół zmiany (np. w `src/`) czytaj tylko wtedy, gdy z samego diffu nie wynika,
   co klient zobaczy albo ile zapłaci.

## Format (obowiązkowy)

Pierwsza linia to zwykły tekst (nie nagłówek Markdown):

```
Rezerwo – zmiany <data>
```

- Znak między „Rezerwo” a „zmiany” to półpauza `–` (nie myślnik `-`).
- Datę podaje użytkownik. Jeśli jej nie podał, zostaw dosłownie `<data>`. Nigdy nie wymyślaj daty.

Potem dokładnie dwie sekcje, w tej kolejności:

```
## Co nowego
- co się zmieniło, z wartościami przed i po

## Co to oznacza dla Ciebie
- jak zmiana wpływa na klienta w praktyce
```

- Łącznie najwyżej 5 punktów w obu sekcjach.
- Kwoty podawaj w złotych tak, jak formatuje je aplikacja: `400.00 zł`. Czas podawaj w godzinach.
- Żadnych nazw plików, funkcji, typów ani rozszerzeń (`.ts`), żadnego żargonu (np. „refaktor”, „floor”, „round”).
- Całość do 1200 znaków.

## Zasady treści

- Uwzględniaj tylko zmiany, które klient zauważy. Pomijaj testy, refaktory i zmiany wewnętrzne.
- Jeśli diff podaje datę wejścia zmiany w życie (np. w komentarzu „od 1 kwietnia”), napisz ją.
- Każdą zmianę opisz zgodnie z diffem: jeśli jest korzystniejsza dla klienta, powiedz to;
  jeśli mniej korzystna, powiedz to wprost. Nie dopisuj zalet ani wad, których diff nie pokazuje.
- Nie przesadzaj ze skalą zmiany. Jeśli efekt jest drobny (np. grosz różnicy), napisz, że jest drobny.
- Nie obiecuj niczego, czego kod w diffie nie robi.

## Wynik

Odpowiedz wyłącznie gotową informacją, bez wstępu i bez komentarza na końcu.
