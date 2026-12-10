# EX-1 Nowy skill: release-notes (informacja o zmianach dla klientów)

Ticket warsztatowy, przykładowy. Plan: `.plans/EX-1.md`.

## Problem

Po każdej zmianie widocznej dla klientów ktoś ręcznie pisze krótką informację „co się zmieniło”.
Notki mają różny format, czasem zawierają nazwy z kodu albo żargon, a czasem opisują zmiany,
których klient nie zauważy (testy, refaktory).

## Dla kogo

Klienci Rezerwo, czyli osoby rezerwujące sale konferencyjne. Nie programiści.

## Zakres

Skill `release-notes` zamienia `changes.diff` na krótką informację dla klientów.

## Kryteria akceptacji

1. Notka jest po polsku.
2. Pierwsza linia to `Rezerwo – zmiany <data>` (z półpauzą).
3. Notka ma sekcje `## Co nowego` i `## Co to oznacza dla Ciebie`, w tej kolejności.
4. Łącznie najwyżej 5 punktów.
5. Bez nazw z kodu (plików, funkcji, typów).
6. Bez żargonu wewnętrznego.
7. Tylko zmiany, które klient zauważy.
