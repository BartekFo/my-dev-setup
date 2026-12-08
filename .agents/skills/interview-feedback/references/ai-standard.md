# Standard pracy z AI (frontend, MasterBorn)

U nas AI pisze większość kodu. Developer odpowiada za kontekst, plan i ocenę wyniku.

| Obszar | Minimum na juniora | Poziom docelowy (junior+ / mid) |
|---|---|---|
| Narzędzia | Pracuje z agentem w IDE lub terminalu, z dostępem do kodu. Nie kopiuje kodu do zewnętrznego czatu. | Świadomie dobiera model i narzędzie do zadania. Zna koszty i limity. |
| Kontekst | Daje agentowi konkretny kontekst: ticket, miejsce w kodzie, błąd. Zaczyna nową sesję, gdy agent się zapętla albo zmyśla. | Wie, co się dzieje przy przepełnieniu kontekstu i kiedy go kompaktować. Ustawia kontekst projektu w plikach CLAUDE.md / AGENTS.md. |
| Plan | Przy większym zadaniu najpierw ustala z agentem plan, potem daje mu małe kroki. | Dzieli pracę na subagentów: research, implementacja, review. |
| Skille i MCP | Używa gotowych skilli i wie, czym skill różni się od promptu. | Pisze własne skille do powtarzalnych zadań. Używa MCP. Zna popularne zestawy skilli i ich autorów (np. Matt Pocock, Addy Osmani). |
| Weryfikacja | Czyta i rozumie każdą zmianę, zanim ją zgłosi. Potrafi wyjaśnić kod, który wygenerowało AI. | Weryfikuje automatycznie: testy, linter, typy, CI, review w osobnym agencie. |
| Ocena | Kwestionuje decyzje agenta, których nie rozumie. | Ocenia, czy rozwiązanie zaproponowane przez AI ma sens architektonicznie (np. czy wybór Next.js jest uzasadniony). |
| Bezpieczeństwo | Nie wkleja sekretów ani danych klienta do modeli i narzędzi spoza zatwierdzonych przez firmę. | Wie, które dane klienta mogą trafić do modelu, i pilnuje tego w zespole. |

## Jak zapisać wniosek

Sekcja „Praca z AI” kończy się jednym zdaniem: na którym poziomie jest kandydat i czego brakuje mu do kolejnego. Przykłady:

- „Spełnia minimum i ma część poziomu docelowego (subagent do review). Brakuje własnych skilli, MCP i automatycznej weryfikacji.”
- „Spełnia minimum tylko częściowo: wynik agenta kopiował do zewnętrznego czatu bez dostępu do kodu.”
