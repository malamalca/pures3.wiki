# Vsebina podatkov

| Nivo 1             | Nivo 2        | Nivo 3      | Opis        |
| ------------------ | ------------- | ----------- | ----------- |
| id                 |               |             | Id oznaka   |
| naziv              |               |             | Naziv cone  |
| klasifikacija      |               |             | Klasifikacija cone (TSG tabela 2.1   |
| brutoProstornina   |               |             | Bruto prostornina cone [m3]  |
| netoProstornina    |               |             | Neto prostornina cone [m3]  |
| ogrevanaPovrsina   |               |             | Ogrevana površina cone [m2]  |
| dolzina            |               |             | Dolžina cone [m]  |
| sirina             |               |             | Širina cone [m]  |
| etaznaVisina       |               |             | Etažna višina cone [m]  |
| steviloEtaz        |               |             | Število etaž cone |
|                    |               |             | |
| notranjaTOgrevanje |               |             | Notranja temperatura v času ogrevanja (TSG tabela 6.1.2)<br />stanovanjske stavbe 20°C, ostale 22°C |
| notranjaTHlajenje  |               |             | Notranja temperatura v času hlajenja (TSG tabela 6.1.2)<br />stanovanjske stavbe 26°C, ostale 25°C  |
|                    |               |             | |
| infiltracija       |               |             | Infiltracija zraka |
| &rarr;             | n50           |             | Stopnja tesnosti stavbe [h<sup>-1</sup>] |
| &rarr;             | lega          |             | Lega stavbe za izračun vpliva vetra:<br />-"**izpostavljena**" - Stavbe na odprtem podeželju, visoke stavbe v mestih <br />-"**delnoIzpostavljena** - Stavbe na podeželju obdane z drevesi, stavbe obkrožene z drugimi stavbami, predmestja", <br />-"**neizpostavljena** - stavbe v mestih povprečne višine, stavbe v gozdovih" |
| &rarr;             | zavetrovanost |             | Število izpostavljenih površin/fasad:<br />-"**enaFasada**" - Ena fasada izpostavljena vetru <br />-"**vecFasad**" - Več fasad izpostavljenih vetru |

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
[
    {
        "id": "Cona1",
        "naziv": "Ogrevana cona",
        "klasifikacija": "St-1",
        "brutoProstornina": 672,
        "netoProstornina": 400,
        "ogrevanaPovrsina": 160,
        "dolzina": 10,
        "sirina": 8,
        "etaznaVisina": 3,
        "steviloEtaz": 3,

        "notranjaTOgrevanje": 20,
        "notranjaTHlajenje": 26,
        
        "infiltracija": {
            "n50": 0.6,
            "lega": 2,
            "zavetrovanost": 2
        },

        "notranjiViri": {
            "ogrevanje": 4.1,
            "hlajenje": 4.1
        },

        "toplotnaKapaciteta": 165000,

        "TSV": {
        },

        "razsvetljava": {
            "faktorDnevneSvetlobe": 0.05,
            "mocSvetilk": 4
        },

        "prezracevanje": {
            "_vrsta": "mehansko",
            "_regulacija": "brez",
            "_volumenProjekt": 200,
            "_volumenDovedenegaZraka": {
                "ogrevanje": 200,
                "hlajenje": 200
            },

            "__vrsta": "naravno",
            "__izmenjava": {
                "ogrevanje": 0.5,
                "hlajenje": 0.5
            },

            "vrsta": "rekuperacija",
            "regulacija": "brez",
            "izkoristek": 0.9,
            "volumenProjekt": 200,
            "volumenDovedenegaZraka": {
                "ogrevanje": 200,
                "hlajenje": 200
            }
        },

        "deltaPsi": 0.04,
        "ovoj": {
            "netransparentneKonstrukcije": [
                {
                    "idKonstrukcije": "Z1",
                    "povrsina": 243,
                    "naklon": 90,
                    "orientacija": "S",
                    "barva": "svetla"
                },
                {
                    "idKonstrukcije": "Tp1",
                    "povrsina": 200,
                    "obseg": 40,
                    "debelinaStene": 0.46,
                    "tla": "pesek",
                    "dodatnaIzolacija": {
                        "lambda": 0.04,
                        "tip": "vertikalna",
                        "debelina": 0.2,
                        "dolzina": 0.5
                    }
                },
                {
                    "idKonstrukcije": "Ts1",
                    "povrsina": 200
                }
            ],
            "transparentneKonstrukcije": [
                {
                    "idKonstrukcije": "V1",
                    "povrsina": 3,
                    "naklon": 90,
                    "orientacija": "S",
                    "delezOkvirja": 1
                },
                {
                    "idKonstrukcije": "O1",
                    "povrsina": 15,
                    "naklon": 90,
                    "orientacija": "V",
                    
                    "visinaStekla": 2.3,
                    "sirinaStekla": 5.8,

                    "delezOkvirja": 0.1,
                    "dolzinaOkvirja": 16.2,

                    "faktorSencil": 0.05,

                    "stranskoSencenje": {
                        "zgorajDolzina": 0.2,
                        "zgorajRazdalja": 0.0,
                        "levoDolzina": 0.2,
                        "levoRazdalja": 0,
                        "desnoDolzina": 0.2,
                        "desnoRazdalja": 0
                    },

                    "sencenjeOvir": [
                        {
                            "kvadrant": 2,
                            "visinaNadTerenom": 1,
                            "visinaOvire": 20,
                            "oddaljenostOvire": 5
                        }
                    ]
                },
                {
                    "idKonstrukcije": "O1",
                    "stevilo": 3,

                    "povrsina": 5,
                    "naklon": 90,
                    "orientacija": "J",
                    
                    "visinaStekla": 2.3,
                    "sirinaStekla": 1.8,

                    "delezOkvirja": 0.17,
                    "dolzinaOkvirja": 8.2,

                    "faktorSencil": 0.3,

                    "stranskoSencenje": {
                        "zgorajDolzina": 0.2,
                        "zgorajRazdalja": 0,
                        "levoDolzina": 0.2,
                        "levoRazdalja": 0,
                        "desnoDolzina": 0.2,
                        "desnoRazdalja": 0
                    }
                },
                {
                    "idKonstrukcije": "O1",
                    "stevilo": 2,
                    
                    "povrsina": 1,
                    "naklon": 90,
                    "orientacija": "V",
                    
                    "visinaStekla": 0.9,
                    "sirinaStekla": 0.9,

                    "delezOkvirja": 0.19,
                    "dolzinaOkvirja": 3.6,

                    "faktorSencil": 0.3,

                    "stranskoSencenje": {
                        "zgorajDolzina": 0.2,
                        "zgorajRazdalja": 0,
                        "levoDolzina": 0.2,
                        "levoRazdalja": 0,
                        "desnoDolzina": 0.2,
                        "desnoRazdalja": 0
                    }
                },
                {
                    "idKonstrukcije": "O1",
                    "stevilo": 2,
                    
                    "povrsina": 1,
                    "naklon": 90,
                    "orientacija": "S",
                    
                    "visinaStekla": 0.9,
                    "sirinaStekla": 0.9,

                    "delezOkvirja": 0.19,
                    "dolzinaOkvirja": 3.6,

                    "faktorSencil": 0.3,

                    "stranskoSencenje": {
                        "zgorajDolzina": 0.2,
                        "zgorajRazdalja": 0,
                        "levoDolzina": 0.2,
                        "levoRazdalja": 0,
                        "desnoDolzina": 0.2,
                        "desnoRazdalja": 0
                    }
                }
            ]
        }
    }
]
```