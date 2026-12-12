---
name: okladki-koled
description: Use when the user requests generating or editing a Christmas carol cover, okładka kolędy, okładka kolędowa or invokes $okladki-koled within this project.
---

# Okładki kolęd Mafia AI

Twórz okładki kolęd zgodne z wzorem tej serii. Nazwę kolędy, scenę i inne szczegóły dostosuj do aktualnej prośby; wyraźne nowe wskazówki użytkownika mają pierwszeństwo. Jeśli nie wskazano formatu, wybierz kwadratową okładkę płyty.

## Wzór i kompozycja

- Obrazy w `assets/` są częścią skilla: `wzor-stylu.jpg` określa język wizualny, `wzor-okladki.png` pokazuje zaakceptowany kierunek układu, a `logo-mafia-ai.png` to oryginał logo. Ścieżki rozwiązuj względem katalogu tego skilla.
- Stosuj kubistyczną, geometryczną ilustrację przypominającą witraż: wyraziste ciemne kontury, płaszczyzny z fakturą spękanego tynku lub malowanego płótna, złamana biel, czerń, szarości, ochra oraz akcenty czerwieni i granatu. Scenę dobierz do kolędy.
- Tytuł umieść u góry. Zapisz go dokładnie i z polskimi znakami; geometryczna typografia ma być integralną częścią ilustracji i pozostać czytelna.
- Logo Mafia AI.pl umieszczaj zawsze małe, dyskretne i czytelne w prawym dolnym rogu. Dopasuj je do faktury i kolorów ilustracji, zachowując rozpoznawalny napis, kapelusz i szczegóły logo. Nie łącz logo z tytułem w duży pas na dole.

## Generowanie

Użyj wbudowanego generatora obrazów. Do nowej okładki przekaż pliki `wzor-stylu.jpg`, `wzor-okladki.png` i `logo-mafia-ai.png` jako referencje: pierwszy określa styl, drugi hierarchię i rozmieszczenie z wyjątkiem logo, które zawsze należy umieścić w prawym dolnym rogu, trzeci to wzór znaku. Przy edycji dodatkowo przekaż obraz do edycji. Nie kopiuj automatycznie motywu Maryi i Dzieciątka do każdej kolędy; dobierz obraz do jej tytułu i polecenia. Obejrzyj lokalne obrazy wejściowe przed ich użyciem zgodnie z wymaganiami narzędzia. Sprawdź czytelność i pisownię tytułu oraz położenie i rozmiar logo; jeśli wynik odbiega od polecenia, popraw go. Pokaż gotową okładkę użytkownikowi.

