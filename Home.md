# Pozdravljeni v PHPures 3

## Kaj je PHPures 3?

To je tehnični program za izračun gradbene fizike po pravilniku PURES 3 in tehnični smernici.

## Kako se program namesti?

PHPures 3 je PHP aplikacija, ki trenutno nima uporabniškega vmesnika in "inštalacija" ni možna.

Vnos podatkov o stavbi, konstrukcijah, conah, ovoju in TSS sistemih se pripravi v tekstovnih datotekah v formatu __json__, v ustrezni strukturi. 

Ko so podatki pripravljeni, se požene izračun v ukazni vrstici, ta pa izvede vse izračune ter pripravi .html datoteke za ogled rezulatov ter pdf datoteko z izkazom gradbene fizike.

## Kaj potrebujem za zagon PHPures 3?

Za uporabo aplikacije potrebujete okolje [PHP](https://www.php.net/) in [Composer](https://getcomposer.org/)
Za namestitev omenjenih komponent sledite naslednjim korakom:

1. Prenesite [PHP](https://windows.php.net/downloads/releases/php-8.2.6-nts-Win32-vs16-x64.zip)
2. Zip datoteko razširite na trdi disk računalnika, v mapo C:\php
3. Zaženite ukazno vrstico (tipka "Win"+R, vpišete `cmd` in "Enter")
4. PHP dodajte v seznam privzetih poti z ukazom `setx path "%path%;C:\php\"`
5. Prenesite in namestite [Composer](https://getcomposer.org/Composer-Setup.exe).
6. Namestite PHPures 3 z ukazom `composer create-project --no-dev malamalca/pures3`.