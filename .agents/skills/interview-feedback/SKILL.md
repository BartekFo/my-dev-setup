---
name: interview-feedback
description: >
  Twórz feedback po rozmowie technicznej z kandydatem na podstawie
  transkryptu. Użyj, gdy użytkownik podaje transkrypt rozmowy
  rekrutacyjnej i chce feedback wewnętrzny, pola do Levera albo
  porównanie kandydatów. Wynik: FEEDBACK_INTERVIEW_FINAL.md w folderze
  kandydata oraz dwa pola formularza Lever.
---

# Interview feedback

Feedback po rozmowie technicznej z kandydatem na developera (domyślnie frontend). Przy innej roli dopasuj tematy w sekcji "Wiedza techniczna" do jej stacku. Czytają go trzy grupy: drugi rekruter i seniorzy (kalibracja oceny), HR (decyzja i kontakt z kandydatem) oraz sam kandydat (część, którą HR mu przekaże). Dlatego każda obserwacja musi mieć oparcie w transkrypcie, a część dla kandydata musi być uczciwa i życzliwa.

Ten skill dotyczy rozmowy. Ocenę samego zadania domowego robi `recruitment-checker`.

## Dane wejściowe

Wymagany jest transkrypt (wklejony tekst albo ścieżka do pliku). Pozostałe dane weź z wiadomości użytkownika i z folderu kandydata:

- imię i nazwisko kandydata, rekruterzy, czas rozmowy
- poziom roli (np. junior+) i kontekst projektu (stack, deadline, wsparcie w zespole)
- format rozmowy (omówienie zadania, pytania techniczne, AI)
- wrażenia rekrutera po rozmowie
- wcześniejszy feedback o kandydacie
- decyzja (hire / no hire), jeżeli już zapadła

Jeżeli brakuje poziomu roli albo nazwiska kandydata, zapytaj raz. Braku pozostałych danych nie traktuj jako blokady: pracuj z tym, co jest, i wypisz braki na końcu.

## Przygotowanie

1. Przeczytaj cały transkrypt. Ustal, który mówca jest kandydatem. Pomiń fragmenty, które nie są częścią rozmowy (np. prywatne rozmowy przed startem albo po zakończeniu). Nie cytuj ich i nie wyciągaj z nich wniosków.
2. Sprawdź, czy w bieżącym katalogu istnieje `candidates/<kandydat>/`. Jeżeli tak, przeczytaj `FEEDBACK.md` (review zadania) i materiały do rozmowy. Jeżeli nie, utwórz `candidates/<imie-nazwisko>/`.
3. Jako wzór formatu przeczytaj `references/example-feedback.md` i zachowaj jego układ. Jeżeli w `candidates/` są już pliki `FEEDBACK_INTERVIEW_FINAL.md` innych kandydatów, przeczytaj też najnowszy, aby feedbacki w zespole były spójne.
4. Przeczytaj `references/ai-standard.md`. Według niego oceniasz pracę z AI.

## Wynik 1: feedback wewnętrzny

Zapisz jako `candidates/<kandydat>/FEEDBACK_INTERVIEW_FINAL.md`. Układ:

1. Nagłówek: rekruterzy, czas, format rozmowy.
2. TL;DR: rekomendacja, poziom, potem 4-6 zdań z najważniejszymi obserwacjami i głównym ryzykiem.
3. Sekcje tematyczne, każda z listą "Mocne strony" i "Słabe strony":
   - Zadanie rekrutacyjne (albo "Doświadczenie i rola", jeżeli zadania nie omawiano)
   - Wiedza techniczna
   - Praca z AI, oceniona według `references/ai-standard.md` i zakończona jednozdaniowym wnioskiem: na którym poziomie standardu jest kandydat i czego brakuje mu do kolejnego
   - Soft skills i komunikacja (lista punktów z ✅ albo ⚠️)
   - Motywacja (powody zmiany, kierunek rozwoju, ryzyko niedopasowania do roli)
4. Podsumowanie z tabelą ocen 1-4 i decyzją. Dodaj tę sekcję tylko wtedy, gdy użytkownik podał decyzję.

Zasady dla treści:

- Opisuj zachowanie, nie etykietę. Zamiast "słabo zna Next.js" napisz, co kandydat powiedział i czego zabrakło: "Nie wiedział, że komponent z `'use client'` dalej renderuje się na serwerze".
- Odróżniaj trzy sytuacje, bo znaczą co innego dla oceny: kandydat odpowiedział sam, odpowiedział po naprowadzeniu, odpowiedzi udzielił rekruter. Jeżeli kandydat sam poprawił błędną odpowiedź, zapisz to.
- Zwracaj uwagę na sposób odpowiadania: czy odpowiada wprost, czy krąży wokół tematu, jak często prosi o powtórzenie pytania i czy otwarcie mówi "nie wiem".
- Nie oceniaj na minus zachowań, które wynikają z formatu rozmowy. Przykład: kandydat nie pamiętał szczegółów zadania, bo nie wiedział, że może zajrzeć do kodu.
- Cytuj krótko i tylko wtedy, gdy cytat pokazuje coś, czego parafraza nie odda.
- Jeżeli jest wcześniejszy feedback, porównaj: gdzie jest postęp, gdzie regres, które uwagi się powtarzają.
- Wrażenia rekrutera traktuj jako hipotezy do sprawdzenia w transkrypcie. Potwierdzone włącz do feedbacku. Te, których transkrypt nie potwierdza, wypisz osobno w odpowiedzi.
- Transkrypt powstaje automatycznie i ma luki oraz przekręcone słowa. Nie zgaduj brakujących fragmentów. Jeżeli ocena punktu zależy od takiego fragmentu, zaznacz to.
- Nie dopisuj faktów spoza transkryptu i danych (nazwy firm, staż, technologie). Niepewne rzeczy oznacz jako "do wyjaśnienia".
- Bez znaczników czasu. Najwyżej jedna tabela (oceny).

## Rekomendacja i oceny

Decyzja należy do rekruterów.

- Użytkownik podał decyzję: wpisz ją do TL;DR i do sekcji Podsumowanie.
- Decyzji nie ma: wpisz "Rekomendacja: wstrzymana" i pomiń sekcję Podsumowanie. Swoją propozycję rekomendacji i ocen z uzasadnieniem podaj w odpowiedzi, poza plikiem.

Jeżeli użytkownik pyta o porównanie z innym kandydatem, podaj je w odpowiedzi jako tabelę obszar po obszarze. Nie zapisuj porównania w pliku kandydata. Zaznacz, gdy formaty rozmów były różne.

## Wynik 2: dwa pola formularza Lever

Przygotuj je tylko wtedy, gdy decyzja jest znana. Podaj w odpowiedzi jako zwykły tekst bez markdownu, każde pole w osobnym bloku do skopiowania.

**"Overall opinion/feedback for candidate"**: tekst, który HR może przekazać kandydatowi. Trzecia osoba, życzliwy i konkretny ton. Układ: jedno zdanie o rozmowie, mocne strony, obszary do rozwoju, podsumowanie.

Podsumowanie wskazuje postawy i kierunki rozwoju, a nie listę technologii do nauki. Szczegóły techniczne są już w obszarach do rozwoju. Przykładowe kierunki: głód wiedzy o pracy z AI i śledzenie tego obszaru, regularne podważanie własnego rozumienia ("czy na pewno wiem, dlaczego to działa tak, a nie inaczej?"), niezależnie od frameworka.

Pomiń tu rzeczy tylko wewnętrzne: oceny liczbowe, notatki o motywacji, podejrzenia, których rekruterzy nie są pewni, porównania z innymi kandydatami.

**"Do you recommend to hire this candidate (Yes/No)?"**: zacznij od "Yes" albo "No" z poziomem roli. Potem 2-3 krótkie akapity: główny powód decyzji, ryzyko dla projektu, co przemawia za kandydatem. Tu mogą wejść punkty wewnętrzne.

## Styl

Pisz po polsku, prostymi zdaniami: strona czynna, jedna myśl w zdaniu, bez idiomów i metafor. Terminy techniczne i nazwy własne zostaw w oryginale.

## Odpowiedź końcowa

Podaj:

- ścieżkę do pliku
- propozycję rekomendacji i ocen, jeżeli decyzja była otwarta
- listę rzeczy do sprawdzenia przed wysłaniem: niepewne fakty, luki w transkrypcie, punkty zbyt ostre dla kandydata
