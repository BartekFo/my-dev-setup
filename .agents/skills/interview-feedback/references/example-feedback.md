# Feedback z rozmowy technicznej: Jan Kowalski (jkowalski)

Rekruter: Rekruter A. Czas: ok. 80 min. Format: doświadczenie, omówienie zadania ConfigureFlow, praca z AI, pytania techniczne (pobieranie danych, stan, Next.js i renderowanie, biblioteki UI), sytuacje zespołowe, pytania kandydata. Zadanie oceniono wcześniej na PROCEED. Ostrzeżenia z review: CFG-147 (🔴) bez próby naprawy, słaby opis rozwiązań, kod wyraźnie lepszy niż opis (AI).

---

## TL;DR

**Rekomendacja: tak, przechodzi dalej.**
**Poziom: junior.** Komercyjnie pracował jako jedyny frontend w zespole ok. 7 osób: React 17/18 na Create React App, Radix (headless), Sass, backend w Spring.

Jan pracuje na co dzień w React i zna biblioteki, których używamy w projektach: RTK Query, Redux, Radix, shadcn, Tailwind.
Z AI pracuje na poziomie, który pozwoli mu wejść do naszych projektów. Ma osobną sesję na każde zadanie, daje agentowi konkretny kontekst i używa osobnego subagenta do review.
Zadanie rozumie i potrafi je obronić. Sam wyjaśnił błąd ceny (CFG-142) i wybór `AbortController`. O CFG-147, którego nie naprawił, mówił szczerze.
Technicznie nie jest najmocniejszy. Nie odróżnił React Server Components od SSR, nie znał hydracji i nie wyjaśnił, dlaczego w CFG-148 zamienił `splice` na `filter`. To luki do uzupełnienia na etapie juniora.
Sam uczy się poza pracą (Next.js, Tailwind, nowe modele AI), więc jest szansa, że szybko je nadrobi.

---

## 1. Zadanie rekrutacyjne

**Mocne strony**
- **CFG-152 (dostępność).** Sam podał powód, dla którego zrobił ticket z etykietą Low jako trzeci: w opisie było ryzyko złamania kontraktu.
- **CFG-142 (cena $0.00).** Wyjaśnił sam: data była porównywana z ID requestu, więc porównanie zawsze było błędne. Wybrał `AbortController`, aby anulować starsze requesty.
- **CFG-147 (share link).** Szczerze opisał, że nie odtworzył błędu, odłożył go i zabrakło czasu. W normalnej pracy zapytałby testera.
- **Podział komponentu.** Otworzył kod i wymienił konkretne części: render helpery, header, sekcję opcji, preview panel, podsumowanie. Sam dodał, że po podziale łatwiej pisać testy.

**Słabe strony**
- **Priorytety.** Zaczął od etykiet z boardu, a dopiero potem czytał opisy. Kolejność wyszła dobra, ale warto zaczynać od opisów, bo etykiety bywają mylące.
- **CFG-148 (crash).** Po sprawdzeniu kodu poprawnie podał brak obsługi typu toggle. Drugiej połowy (mutacja stanu przez `splice`) nie wyjaśnił. Odpowiedź podał rekruter.
- **Struktura folderów.** Podejście `features/` lub `modules/` dla kodu domenowego zaproponował rekruter.

---

## 2. Wiedza techniczna

**Mocne strony**
- **Pobieranie danych.** Pracował z RTK Query. Sam opisał stany ładowania i błędu, cache oraz odświeżanie zapytań po mutacji.
- **Context a Redux.** Sam wyjaśnił, że zmiana w Context odświeża każdego konsumenta, a w Reduxie selektory ograniczają re-rendery.
- **shadcn a Radix.** Poprawnie wyjaśnił, że shadcn generuje komponenty w naszym kodzie.

**Słabe strony**
- **RSC a SSR.** Zapytał, czy to nie jest to samo. Uznał, że `'use client'` oznacza renderowanie tylko po stronie klienta. Wyjaśnienie podał rekruter.
- **Hydracja.** Powiedział, że nie wie.
- **Alternatywy.** Nie pamiętał bibliotek stanu innych niż Redux (Zustand podał rekruter).

---

## 3. Praca z AI

**Mocne strony**
- **Kontekst.** Najpierw sam odtwarza błąd. Potem daje agentowi ticket, miejsce w kodzie i błąd z konsoli. Każde zadanie robi w osobnej sesji.
- **Subagenci.** Jeden pisze kod, drugi robi review, bo ma „świeże spojrzenie”.
- **Skille.** Korzysta z gotowego zestawu skilli. Poprawnie wyjaśnił różnicę między skillem a promptem.

**Słabe strony**
- **Context window.** Nie wiedział, co się dzieje po przekroczeniu limitu.
- **Własne skille.** Nie pisał żadnego.
- **Weryfikacja.** Nie wymienił testów, lintera ani CI.

**Wniosek:** spełnia minimum i ma część poziomu docelowego (subagent do review). Brakuje własnych skilli, MCP i automatycznej weryfikacji.

---

## 4. Soft skills i komunikacja

- **Szczerość:** otwarcie mówi „nie wiem” i nie zgaduje na siłę. ✅
- **Konflikt z seniorem w PR:** porównałby oba rozwiązania i zapytał seniora o powód. Pytanie do seniora padło po dopytaniu. ✅/⚠️
- **Feedback:** małe sprawy załatwia prywatnie, wyżej zgłasza, gdy problem się powtarza. ✅
- **Struktura odpowiedzi:** odpowiedzi są krótkie i czasem trzeba było dopytać o szczegóły. ⚠️
- **Pytania do nas:** pięć (chmura, rotacja między projektami, ciekawe projekty, sprzęt, atmosfera). ✅

---

## 5. Motywacja

- Szuka nowocześniejszego stacku i bardziej różnorodnych zadań.
- Uczy się sam: Tailwind, Next.js na własnym projekcie, nowe modele AI.
- Ryzyko niedopasowania jest niskie.

---

## 6. Podsumowanie

| Obszar | Ocena (1-4) |
|---|---|
| Zadanie i priorytetyzacja | 3 |
| Podstawy React | 2-3 |
| Wiedza o ekosystemie (frameworki, renderowanie, biblioteki) | 2 |
| Praca z AI | 3 |
| Komunikacja i praca w zespole | 3 |
| Samodzielny rozwój | 3 |

**Decyzja:** przechodzi dalej na juniora. Pracuje w React, zna biblioteki z naszych projektów, a pracę z AI ma na poziomie, który pozwoli mu pracować u nas od początku. Luki w renderowaniu i w niemutowalności stanu trzeba uzupełnić we wdrożeniu.
