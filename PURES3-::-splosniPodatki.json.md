# Vsebina podatkov

| Nivo 1      | Nivo 2      | Nivo 3      | Opis        |
| ----------- | ----------- | ----------- | ----------- |
| stavba| | | |
| &rarr; | naziv | | _Naziv elaborata oz. predmetne stavbe_ |
| &rarr; | lokacija| | _Lokacija gradnje - kraj, ulica,.._ |
| &rarr; | KO | | _Katastrska občina_ |
| &rarr; | parcele | [] | _Seznam predmetnih parcel (npr. `"123/4", "234/5"`)_ |
| &rarr; | koordinate| | |
| &rarr; | &rarr; | X | _X koordinata lokacije v GK sistemu_ |
| &rarr; | &rarr; | Y | _Y koordinata lokacije v GK sistemu_ |
| &rarr; | klasifikacija | | _CC-Si klasifikacija stavbe_ |
| &rarr; | vrsta| | _Vrsta stavbe po TSG ("enostavna", "manjzahtevna", "zahtevna")_ |
| &rarr; | tip | | _Tip gradnje ("nova", "celovitaobnova")_ |
| &rarr; | javna| | _Ali je predmetna stavba javna ali ne (true/false)_ |
| investitorji | [] | | |
| &rarr; | naziv | | _Naziv podjetja ali ime in priimek_ |
| &rarr; | naslov | | _Ulica, poštna št., kraj_ |
| vodjaProjekta | | | _Naziv vodje projekta in ZAPS/IZS številka_ |
| izdelovalec| | | _Naziv izdelovalca elaborata_ |
| stevilkaElaborata| | | _Številka elaborata_ |
| datum| | | _Datum in kraj elaborata_ |

# Primer strukture
```
{
    "stavba": {
        "naziv": "Testni Projekt",
        "lokacija": "Mestna cesta 12",
        "KO": "Ljubljana",
        "parcele": ["123/4"],
        "koordinate": {
            "X": 116215,
            "Y": 469925
        },
        "klasifikacija": "11100",
        "vrsta": "manjzahtevna",
        "tip": "nova",
        "javna": false
    },
    "investitorji": [
        {
            "naziv": "Janez Novak",
            "naslov": "Mestna cesta 12, 1000 Ljubljana"
        }
    ],
    "vodjaProjektiranja": "Franc Pavlin, udia, ZAPS 1122",
    "izdelovalec": "Franc Pavlin, udia, ZAPS 1122",
    "stevilkaElaborata": "2023-01",
    "datum": "april 2023"
}
```