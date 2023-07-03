# Pozdravljeni v PHPures 3

## Kaj je PHPures 3?

To je tehnični program za izračun gradbene fizike po pravilniku PURES 3 in tehnični smernici.

Vnos podatkov o stavbi, konstrukcijah, conah, ovoju in TSS sistemih se pripravi v tekstovnih datotekah v formatu __json__, v ustrezni strukturi. 

Ko so podatki pripravljeni, se požene izračun v ukazni vrstici, ta pa izvede vse izračune ter pripravi .pdf datoteki z elaboratom in izkazom gradbene fizike.

## Kaj potrebujem za zagon PHPures 3?

PHPures 3 je PHP aplikacija, ki trenutno nima uporabniškega vmesnika, torej **INŠTALACIJA NI POTREBNA**

Za uporabo aplikacije potrebujete okolje [PHP](https://www.php.net/) in [Composer](https://getcomposer.org/).
Za namestitev teh komponent v okolju Windows sledite naslednjim korakom:

1. Prenesite [PHP](https://windows.php.net/downloads/releases/php-8.2.6-nts-Win32-vs16-x64.zip)
2. Zip datoteko razširite na trdi disk računalnika, v mapo `C:\php`
3. Zaženite ukazno vrstico (tipka "Win"+R, vpišete `cmd` in "Enter")
4. PHP dodajte v seznam privzetih poti z ukazom `setx path "%path%;C:\php\"`
5. Prenesite in namestite [Composer](https://getcomposer.org/Composer-Setup.exe)
6. Ustvarite mapo po izbiri (npr. `C:\PHPures3`) in se premaknite vanjo z ukazom `cd C:\PHPures3`
7. V to mapo namestite PHPures 3 z ukazom `composer create-project --no-dev malamalca/pures3`

## Kako pa potem pripravim elaborat in izračunam gradbeno fiziko?

1. Ustvarite mapo za elaborat kjerkoli na vašem računalniku (npr. `D:\Projekti\p2023\03_StanovanjskaHiša\PZI\GradbenaFizika`)
2. Ustvarite podmapo `podatki`, vanjo pa z urejevalnikom besedil shranite .json datoteke z vhodnimi podatki elaborata; začnite s [splosniPodatki.json](https://github.com/malamalca/pures3/wiki/splosniPodatki.json)
3. Ko so vsi vhodni podatki pripravljeni, zaženite ukazno vrstico in v mapi elaborata sprožite izračun z ukazom `C:\PHPures3\bin\pures IzracunProjekta`
4. V podmapi pdf se po uspešnem izračunu izdelata datoteki `elaborat.pdf` in `izkaz.pdf` za predmetni projekt