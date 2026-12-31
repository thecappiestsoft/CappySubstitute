# CappySubstitute – teczka na zastępstwo

🌐 **Opis, zrzuty ekranu i wskazówki dla nauczycieli:** [CappySubstitute na CappySoft.pl](https://cappysoft.pl/2026/12/25/cappysubstitute/)

**Aplikacja: https://app.cappysoft.pl/CappySubstitute/**

Narzędzie dla nauczyciela. Raz przygotowujesz teczkę klasy, a w dniu nieobecności dopisujesz dwa zdania i masz gotową kartkę dla osoby na zastępstwie.

Otwórz `index.html` w przeglądarce. Nie trzeba niczego instalować ani zakładać konta. Aplikacja działa po polsku i po angielsku, także na telefonie.

## Co jest w środku

- **Teczki klas:** plan sali (z CappySeatPlan albo ze zdjęcia), zasady, klucze, materiały i zadania awaryjne.
- **Zastępstwo dziś:** co dzisiaj, na czym skończyliśmy i zadanie awaryjne. Podgląd kartki powstaje od razu.
- **Kartka A4:** pełna, krótka albo tylko z lekcją. Można ją wydrukować, zapisać jako PDF lub skopiować jako tekst. Bardzo długie treści trafiają w całości na drugą stronę.
- **Zadania awaryjne:** 12 gotowych, dla każdego nauczyciela, i własne.
- **Miejsce na odpowiedź** po lekcji.
- **Ostrzeżenie**, gdy na kartkę trafiają słowa o zdrowiu lub sprawach rodzinnych ucznia.
- **Plik z teczkami** dla dyrekcji, z hasłem lub bez.

## Dane

Teczki zostają w przeglądarce na tym komputerze. Nic nie jest wysyłane.

## Testy

    node tools/test.js
    node tools/przegladarka.js

Drugi wymaga Chrome. `node tools/ogladanie.js` zapisuje zrzuty ekranów w `tools/out`.

Licencja MIT. © 2026 [CappySoft.pl](https://cappysoft.pl/)

## Program na Windows, macOS i Linux

Gotowe wersje, które działają bez internetu i przeglądarki, są w [wydaniach](https://github.com/thecappiestsoft/CappySubstitute/releases/latest). Nie mają płatnego podpisu, więc przy pierwszym uruchomieniu system pokaże ostrzeżenie.

Buduje je GitHub Actions z folderu [`desktop/`](desktop): podnieś wersję w `desktop/package.json`, scal zmianę i dodaj tag z tym samym numerem, np. `v1.0.1`. Paczki trafią do szkicu wydania.
