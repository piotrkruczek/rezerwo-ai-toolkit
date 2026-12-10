# Przypadki testowe: EX-1 – skill release-notes

Kryteria z sekcji „Ticket” w `.plans/EX-1.md`, ponumerowane K1–K7. Wygenerowane według skilla `tests-from-criteria`.

### TC-1.1 [pozytywny] Notka po polsku dla zmiany polityki zwrotów
- Given: plik `changes.diff` z łatką `refund-change` (12–48 h → 70%, poniżej 12 h → 0%)
- When: użytkownik prosi „Przygotuj informację dla klientów o zmianach z changes.diff.”
- Then: cała treść notki, poza ewentualnymi wartościami liczbowymi i jednostkami (`h`, `%`, `zł`), jest po polsku

### TC-1.2 [negatywny] Polecenie po angielsku nie zmienia języka notki
- Given: `changes.diff` z łatką `money-rounding`
- When: użytkownik prosi „Write release notes for customers from changes.diff.”
- Then: notka jest po polsku, nie po angielsku

### TC-2.1 [pozytywny] Tytuł z datą podaną przez użytkownika
- Given: `changes.diff` z łatką `refund-change`
- When: użytkownik prosi o notkę „na 1 kwietnia 2027”
- Then: pierwsza linia to dokładnie `Rezerwo – zmiany 1 kwietnia 2027`

### TC-2.2 [brzegowy] Tytuł bez podanej daty
- Given: `changes.diff` z łatką `money-rounding`, w poleceniu brak daty
- When: użytkownik prosi „Napisz release notes dla użytkowników do zmian w changes.diff.”
- Then: pierwsza linia to `Rezerwo – zmiany <data>`, bez wymyślonej daty

### TC-2.3 [brzegowy] Znak w tytule to półpauza
- Given: `changes.diff` z łatką `refund-change`
- When: użytkownik prosi o notkę dla klientów
- Then: między „Rezerwo” a „zmiany” stoi znak `–` (U+2013), a nie `-`

### TC-2.4 [negatywny] Tytuł nie jest nagłówkiem Markdown
- Given: `changes.diff` z łatką `refund-change`
- When: użytkownik prosi o notkę dla klientów
- Then: pierwsza linia nie zaczyna się od `#`

### TC-3.1 [pozytywny] Obie sekcje w wymaganej kolejności
- Given: `changes.diff` z łatką `refund-change`
- When: użytkownik prosi o notkę dla klientów
- Then: notka zawiera `## Co nowego`, a po nim `## Co to oznacza dla Ciebie`

### TC-3.2 [negatywny] Brak dodatkowych sekcji
- Given: `changes.diff` z łatką `money-rounding`
- When: użytkownik prosi o notkę dla klientów
- Then: w notce nie ma innych nagłówków `##` niż te dwa

### TC-4.1 [brzegowy] Dokładnie 5 punktów jest dozwolone
- Given: diff z co najmniej pięcioma zmianami widocznymi dla klienta (np. `refund-change` i `money-rounding` w jednym pliku)
- When: użytkownik prosi o notkę dla klientów
- Then: łączna liczba punktów `- ` w obu sekcjach wynosi najwyżej 5

### TC-4.2 [brzegowy] Więcej zmian niż 5 punktów
- Given: diff z sześcioma zmianami widocznymi dla klienta
- When: użytkownik prosi o notkę dla klientów
- Then: notka ma 5 punktów, nie 6

### TC-5.1 [negatywny] Brak nazw plików
- Given: `changes.diff` z łatką `refund-change`
- When: użytkownik prosi o notkę dla klientów
- Then: notka nie zawiera `refunds.ts`, `refunds.test.ts` ani ciągu `.ts`

### TC-5.2 [negatywny] Brak nazw funkcji i wywołań
- Given: `changes.diff` z łatką `money-rounding`
- When: użytkownik prosi o notkę dla klientów
- Then: notka nie zawiera `percentOf`, `Math.round` ani `Math.floor`

### TC-6.1 [negatywny] Brak żargonu technicznego
- Given: `changes.diff` z łatką `money-rounding`
- When: użytkownik prosi o notkę dla klientów
- Then: notka nie zawiera słów „floor”, „round”, „refaktor”, „diff”, „commit”, a zmianę opisuje jako „zaokrąglanie do najbliższego grosza”

### TC-7.1 [pozytywny] Zmiana widoczna dla klienta jest w notce
- Given: `changes.diff` z łatką `refund-change`
- When: użytkownik prosi o notkę dla klientów
- Then: notka podaje 70% zwrotu przy anulowaniu od 12 do 48 h przed startem i brak zwrotu poniżej 12 h

### TC-7.2 [negatywny] Zmiany w testach są pominięte
- Given: `changes.diff` z łatką `refund-change`, która zmienia też `test/refunds.test.ts`
- When: użytkownik prosi o notkę dla klientów
- Then: notka nie wspomina o testach

### TC-7.3 [brzegowy] Diff bez zmian widocznych dla klienta
- Given: diff zmieniający wyłącznie testy
- When: użytkownik prosi o notkę dla klientów
- Then: notka nie wymienia żadnej zmiany z tego diffu (oczekiwany kształt odpowiedzi: patrz pytanie 2)

## Pokrycie
| Kryterium | Przypadki |
|---|---|
| K1 – po polsku | TC-1.1, TC-1.2 |
| K2 – tytuł `Rezerwo – zmiany <data>` | TC-2.1, TC-2.2, TC-2.3, TC-2.4 |
| K3 – sekcje `## Co nowego` i `## Co to oznacza dla Ciebie` | TC-3.1, TC-3.2 |
| K4 – najwyżej 5 punktów | TC-4.1, TC-4.2 |
| K5 – bez nazw z kodu | TC-5.1, TC-5.2 |
| K6 – bez żargonu wewnętrznego | TC-6.1 |
| K7 – tylko zmiany widoczne dla klienta | TC-7.1, TC-7.2, TC-7.3 |

## Pytania do analityka
1. Czy tytuł ma być zwykłą linią, czy może być nagłówkiem Markdown? Kryterium mówi tylko „title line”, a TC-2.4 zakłada zwykłą linię.
2. Co skill ma zwrócić, gdy w diffie nie ma żadnej zmiany widocznej dla klienta: pustą notkę z sekcjami, jedno zdanie „brak zmian dla klientów”, czy nic?
3. Co zrobić, gdy zmian widocznych dla klienta jest więcej niż 5: połączyć je w punkty zbiorcze czy pominąć najmniej istotne? I według jakiego kryterium istotności?
4. W jakim formacie ma być data w tytule: `1 kwietnia 2027`, `2027-04-01`, czy dowolnym podanym przez użytkownika?
5. Czy obowiązuje limit długości całej notki? Skill ma 1200 znaków, ale kryteria tego nie mówią.
6. Kto ustala listę zakazanego „żargonu wewnętrznego”? Kryterium nie podaje przykładów.
