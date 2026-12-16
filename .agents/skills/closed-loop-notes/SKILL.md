---
name: closed-loop-notes
description: >
  Notatki ze spotkań, które domykają pętlę (closed-loop conversations). Użyj,
  gdy z transkryptu lub notatek robisz podsumowanie spotkania, ustalenia,
  action pointy albo wiadomość na Slacka, oraz gdy sprawdzasz istniejącą
  notatkę. Każde ustalenie dostaje outcome, ownera i deadline.
---

# Closed-loop notes

Notatka po spotkaniu Clients / Growth / Delivery ma **sygnalizować i udowadniać
rzetelność** (filar trust equation). Pisemne domknięcie chroni przed trzema
odruchami: każdy słyszy to, co chce usłyszeć; _gorący ziemniak_ (zakładamy, że
zrobi ktoś inny); _spotkanioza_ (rozmowy bez progresu).

## Kroki

1. **Wyciągnij ustalenia.** Z transkryptu wypisz każde ustalenie. Ustalenie i
   action point to jedno: każde dotyczy albo czynności (ceremonii), albo
   rzeczy (artefaktu), więc zawsze da się wskazać outcome, ownera i deadline.
   Gotowe, gdy każda decyzja z rozmowy ma swój punkt.
2. **Domknij triadę w każdym punkcie** według reguł niżej. Brakujący element
   uzupełnij z transkryptu albo oznacz jako lukę.
3. **Zamień luki na pytania** do konkretnych osób (sekcja _Luki_).
4. **Złóż notatkę** według _Struktury_.
5. **Zrób raport dla autora** (poza notatką): tabela luk, w której każdy punkt
   ma status outcome / owner / deadline (✅ z rozmowy, 💡 propozycja, ❓ brak),
   plus punkty, gdzie warto dodać milestone wcześniej. Gotowe, gdy każdy punkt
   notatki jest w tabeli.

## Triada: reguły

**Outcome** — co konkretnie powstanie, po czym poznamy, że jest zrobione, i
_po co_ (powiązanie z priorytetem: deadline projektu, brak straconego czasu,
start pracy po powrocie). Pisz od tego, co robimy, a nie od tego, czego nie
robimy. Zakaz zostaw na koniec zdania, jeśli komuś na nim zależało.

**Owner** — jedna nazwana osoba, która _drybluje piłkę_: pilnuje progresu,
flaguje ryzyka po drodze, może przekazać zadanie dalej.
- Zespół, firma albo „wszyscy” to nie owner. Przy 2-4 osobach wymień nazwiska
  (do otagowania); przy większej grupie nazwij osobę odpowiedzialną za to, że
  wszyscy wiedzą.
- Owner jest nieznany → owner punktu to osoba, która ustali i zapisze, kto to
  zrobi (zwykle PM/PO).
- Spotkanie do zorganizowania → owner to osoba, która wstawi je do kalendarza.
- Szukaj ownerów po stronie klienta, nie tylko u nas (np. kto przydziela
  reviewerów).

**Deadline** — konkretna data.
- Data padła → wpisz ją.
- Data nie padła → zaproponuj realistyczną, oznacz 💡 i sformułuj miękko:
  _ambition_ / _aspiration_ / „just for our planning, a rough sense is enough”.
  Nigdy nie przedstawiaj propozycji jako ustalonej.
- Akcja przygotowawcza (format, szkic, setup) → rozważ milestone kilka dni
  przed docelowym terminem, żeby nie wyszło za późno.

Przykład (przed → po):
> _Code freeze from Dec 16. No merges to develop or master until the new year.
> Opening PRs and merging into beta branches is fine._
>
> → **Dec 16 – Jan 4: MasterBorn opens PRs and merges into beta branches only**
> (develop/master frozen), so The Atlantic can review everything after the
> break. Owner: Bartek Fórmanowski.

> → **Holiday changelog doc**, linked here and updated with every change during
> the break, so you can start reviewing on day one. Bartek Fórmanowski shares
> the format by Dec 18 and has it final by Jan 4.

## Luki

Każdy ❓ albo 💡 zamień na krótkie pytanie do konkretnej osoby, w tonie
planowania, nie rozliczania: „By the way, Anthony, do you expect reviewer
allocation to happen the same day?”. Proces, który już działa płynnie, nie
wymaga dopisywania triady na siłę (żeby nie wyglądało na rządzenie się) —
wtedy zostaw go w notatce bez zmian i oznacz w raporcie dla autora, niech
autor zdecyduje.

## Struktura

1. Nagłówek: temat + data + uczestnicy.
2. (opcjonalnie) Link do tablicy / materiałów (`<WKLEJ_LINK_TU>`).
3. **Po co się spotkaliśmy** — 1-3 zdania.
4. (opcjonalnie) **Gdzie jesteśmy** — status, fakty bez akcji.
5. **Ustalenia** — każdy punkt: outcome (z „po co”) — owner — deadline.
6. **Pytania otwarte** — luki jako pytania do otagowanych osób.
7. Zamknięcie: otaguj 1-2 kluczowe osoby po imieniu i poproś o pushback, np.
   „@Deb @Anthony, this is my paraphrase — please shout if you don't recognize
   yourself in what I wrote.” Prośba do konkretnej osoby działa; ogólne
   „anyone” rozmywa odpowiedzialność.

### Wariant Slack
`*pogrubienie*`, `_kursywa_`, punktory `•`, bez nagłówków `#`. Zwięźle,
skanowalnie, osoby jako `@imię`.

### Wariant follow-up na priv
Gdy notatka kanałowa już poszła, a triada ma luki: krótka wiadomość do 1-2
kluczowych osób po stronie klienta, np. „Trying to tidy up in my head who does
what and by when (aspirationally) — does this match your understanding?”, a pod
nią same ustalenia z triadą.

### Wariant log.md (TNN master-log w tym folderze)
Wpis na górze: `## <data> · <tytuł>` → `### <Temat>` → `**[ ] Task:**` /
`**Decision:**` / `**Open:**` → `_source:_`. `**[ ] Task:**` niesie outcome +
owner + deadline (💡 dla propozycji); `**Decision:**` tylko dla ustaleń bez
akcji; luki idą do `**Open:**`.

## Checklista przed wysłaniem
- [ ] Każde ustalenie ma outcome z „po co”, jedną nazwaną osobę i datę (💡 =
      propozycja, oznaczona jako taka).
- [ ] Punkty zaczynają się od tego, co robimy.
- [ ] Są ownerzy po stronie klienta tam, gdzie akcja jest po ich stronie.
- [ ] Akcje przygotowawcze mają wcześniejszy milestone, gdzie to potrzebne.
- [ ] Luki są pytaniami do konkretnych osób.
- [ ] Zamknięcie taguje konkretne osoby i prosi o pushback.
