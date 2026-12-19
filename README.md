# MojePierwszeRepo

Repozytorium ćwiczeniowe przygotowane w celu zapoznania się z podstawowymi funkcjami Git i GitHub:
- tworzeniem repozytorium i dodawaniem plików (`Witaj.txt`),
- pracą na gałęziach (`master`, `rozwoj`, `dousuniecia`),
- zgłaszaniem zmian (Pull Request), recenzją kodu oraz rozwiązywaniem problemów (Issues).

## Jak uruchomić / sprawdzić projekt

1. Sklonuj repozytorium:
   ```bash
   git clone https://github.com/Veizeczek/MojePierwszeRepo.git
   cd MojePierwszeRepo
   ```
2. Sprawdź dostępne gałęzie i historię commitów:
   ```bash
   git branch -a
   git log --oneline --graph --all
   ```

## Poprawka 2: Zgłaszanie błędów i Pull Requesty

Każdą zmianę rozwijamy na osobnej gałęzi (np. `rozwoj`, `dousuniecia`), a następnie zgłaszamy przez Pull Request do `master`.
