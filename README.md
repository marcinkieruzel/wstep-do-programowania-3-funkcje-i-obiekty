# Zajęcia 3 — funkcje i obiekty

**Języki programowania (Python)** · Psychologia i informatyka, I rok · Uniwersytet SWPS · 2026/2027

Ćwiczenia do trzecich warsztatów: własne funkcje, klasy i obiekty, metody specjalne, dziedziczenie i kompozycja.

[![Otwórz w Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/marcinkieruzel/wstep-do-programowania-3-funkcje-i-obiekty/blob/main/zajecia-03-cwiczenia.ipynb)

Notatnik: [zajecia-03-cwiczenia.ipynb](zajecia-03-cwiczenia.ipynb). Ćwiczenia z zajęć 1 i 2 są w repozytorium [wstep-do-programowania-swps](https://github.com/marcinkieruzel/wstep-do-programowania-swps).

## Co jest w notatniku

22 zadania w ośmiu sekcjach:

| Sekcja | Zadania |
| --- | --- |
| A. Funkcje | A1 odwrócone pytania · A2 średnia, która się nie wysypie · A3 wyniki standaryzowane (z) · A4 słowa w odpowiedziach otwartych · A5 czy kod osoby jest poprawny? · A6 sortowanie po wybranym kluczu |
| B. Pierwsze klasy | B1 klikacz do liczenia osób · B2 osoba badana · B3 kwestionariusz |
| C. Obiekt pamięta swój stan | C1 skarbonka z historią · C2 wirtualny zwierzak · C3 edytor z cofaniem |
| D. Metody specjalne | D1 ułamki · D2 wektor i robot na planszy · D3 playlista · D4 punkty, które działają z `sum()` |
| E. Właściwości (`@property`) | E1 termometr |
| F. Dziedziczenie | F1 test Stroopa · F2 arena: wojownik kontra mag |
| G. Kompozycja: obiekt w obiekcie | G1 badanie pełne osób · G2 mini-ELIZA |
| H. Projekt na koniec | H1 dziennik nastroju |

## Jak pracować z ćwiczeniami

### Google Colab — bez instalacji

1. Kliknij przycisk **Open in Colab** powyżej.
2. Zaloguj się na konto Google.
3. Kliknij u góry **Skopiuj na Dysk** (*Copy to Drive*) i pracuj na swojej kopii. Bez tego Twoje odpowiedzi znikną po zamknięciu karty.

### VS Code — na własnym komputerze

1. Pobierz repozytorium: zielony przycisk **Code**, potem **Download ZIP** — albo w terminalu:
   ```bash
   git clone https://github.com/marcinkieruzel/wstep-do-programowania-3-funkcje-i-obiekty.git
   ```
2. Otwórz folder w VS Code i utwórz środowisko: Ctrl+Shift+P (na macOS Cmd+Shift+P), wybierz **Python: Create Environment**, potem **Venv** — tak jak na zajęciach 1.
3. Otwórz plik `.ipynb`. Jeśli VS Code zaproponuje rozszerzenie **Jupyter** (Microsoft), zainstaluj je.
4. W prawym górnym rogu kliknij **Select Kernel** i wybierz `.venv`. Jeśli VS Code poprosi o pakiet **ipykernel**, kliknij *Install*.

### Zasady

- Uruchamiaj komórki **po kolei, od góry**: Shift+Enter albo przycisk uruchamiania obok komórki. Kilka zadań korzysta z funkcji i klas z wcześniejszych zadań (np. `srednia` z A2, `OsobaBadana` z B2), więc najpierw uruchom komórki z tamtymi zadaniami.
- Każda komórka ma dwie części. **Górną piszesz Ty**: funkcję albo klasę. Dolna, od linijki `# Sprawdzenie — nie zmieniaj`, jej używa i wypisuje wynik.
- Dopóki nie napiszesz funkcji lub klasy, komórka kończy się błędem `NameError`. To normalne. Dlatego *Run All* zatrzyma się na pierwszym niezrobionym zadaniu: uruchamiaj komórki pojedynczo.
- Pod każdą komórką jest blok **Oczekiwany wynik**. Porównaj z nim to, co wypisał Twój program.
- Wszystkie dane w zadaniach (wyniki, czasy reakcji, wiek osób badanych) są fikcyjne.
