# Opis datoteke

Datoteka cone.json vsebuje definicijo vseh con v stavbi. Seznam con je definiran kot array objektov:

```
[{cona1}, {cona2}, ...]
```

Vsaka cona vsebuje splošne podatke, ti so neposredno v 1. nivoju objekta, kot so "id", "naziv", "klasifikacija",... in sestavljene podatke (pod-objekte) kot so "infiltracija", "TSV",..

# Splošni podatki cone

__`` id ``__
> Šifra cone, ki je lahko poljubna (kratka) beseda, kot npr. "Po-1"

__`` naziv ``__
> Naziv/ime cone, ki jo opisno določa. Npr. "Ogrevan prostor 1"

__`` klasifikacija ``__
> Šifra klasifikacije cone za mesečno metodo po standardu SIST ISO 18523-1 oz. TSG-004 tabela 2.1  
Ena od vrednosti iz seznama "St-1", "St-2", "St-3", "Go-1", "Ho-1", "Po-1", "In-1", "Sd-1", "Ra-1", "Kn-1", "Iz-1", "Iz-2", "Bo-1", "Sp-1"

__`` brutoProstornina ``__
> Prostornina v m<sup>3</sup>, ki jo omejuje toplotni ovoj cone

__`` netoProstornina ``__
> Prostornina zraka v kondicionirani coni v m<sup>3</sup>

__`` ogrevanaPovrsina ``__
> Kondicionirana površina cone m<sup>2</sup>

__`` dolzina``__
> Dolžina cone v m. Uporablja se predvsem za določevanje dolžine razvodov.

__`` sirina ``__
> Širina cone v m. Uporablja se predvsem za določevanje dolžine razvodov.

__`` etaznaVisina ``__
> Etažna višina cone v m. Uporablja se predvsem za določevanje dolžine razvodov.

__`` steviloEtaz ``__
> Število etaž v coni. Uporablja se predvsem za določevanje dolžine razvodov.

__`` deltaPsi ``__
> TSG-004, 8.1.2, 3. odstavek:  
  Za energetsko manj zahtevne stavbe se vpliv toplotnih mostov lahko upošteva z dodatkom ΔΨ<sub>tb</sub>
  specifičnemu koeficientu transmisijskih toplotnih izgub H'<sub>tr</sub> in sicer z vrednostjo
  ΔΨ<sub>tb</sub>=0,04 W/(m²K) pri novogradnjah in pri rekonstruiranih stavbah, ter z vrednostjo
  ΔΨ<sub>tb</sub>=0,06 W/(m²K) pri obstoječih stavbah. Linijska Ψ<sub>tb</sub> W/(mK) in točkovna 
  χ<sub>tb</sub> (W/K) toplotna prehodnost toplotnega mostu se lahko določi tudi po metodologiji za
  energetsko zahtevne stavbe. Izračuni morajo biti priloženi tehničnemu poročilu, vrednosti Ψ<sub>tb</sub>
  in χ<sub>tb</sub> pa navedene v izkazu.

> [!WARNING]
> PHPures še ne omogoča ročni vnos linijskih in točkovnih toplotnih mostov!

__`` toplotnaKapaciteta ``__
> Specifična toplotna kapaciteta [J/m²K] na m2 uporabne površine (TSG tabela 8.10.1)  
> 
> | Konstrukcija               | Opis                                                                     | J/m²K     |
> |----------------------------|--------------------------------------------------------------------------|----------:| 
> | okna, vrata                |                                                                          | 0         |
> | zelo lahke konstrukcije    | Mavčne plošče, lesene obloge,...                                         | 80.000    |
> | lahke konstrukcije         | 5-10 cm votle opeke ali penjenega betona, masivne lesene konstrukcije,.. | 100.000   |
> | srednje težke konstrukcije | 10-20 cm votle opeke ali penjenega betona, vsaj 7cm masivne opeke,...    | 165.000   |
> | težke konstrukcije         | 7-12 cm masivne opeke ali betona,..                                      | 260.000   |
> | zelo težke konstrukcije    | >12 cm polne opeke ali betona,..                                         | 370.000   |

__`` notranjaTOgrevanje ``__
> Notranja temperatura v času ogrevanja (TSG tabela 6.1.2)  
  Stanovanjske stavbe 20°C, ostale 22°C

__`` notranjaTHlajenje ``__
> Notranja temperatura v času ogrevanja (TSG tabela 6.1.2)  
  Stanovanjske stavbe 26°C, ostale 25°C

[__`` > infiltracija ``__](#infiltracija)
> Podobjekt za infiltracijo zraka v coni.

[__`` > notranjiViri ``__](#notranji-viri)
> Podobjekt za podatke o notranjih virih v coni.

[__`` > TSV ``__](#tsv)
> Podobjekt za podatke o topli sanitarni vodi v coni.

[__`` > razsvetljava ``__](#razsvetljava)
> Podobjekt za podatke o razsvetljavi v coni.

[__`` > prezracevanje ``__](#prezracevanje)
> Podobjekt za podatke o prezračevanju v coni.

[__`` > ovoj ``__](#ovoj)
> Podobjekt za podatke o ovoju cone.

## Infiltracija

__`` n50 ``__
> Stopnja tesnosti stavbe [h<sup>-1</sup>]  
  Število izmenjav zraka pri dogovorjeni (predpisani) razliki v zračnem tlaku v stavbi in v okolici,
  ki se ustvari z ventilatorjem v času preizkusa tesnosti, če ni navedeno drugače, pri 50 Pa

__`` lega ``__
> Lega stavbe za izračun vpliva vetra:
> - "**izpostavljena**" - Stavbe na odprtem podeželju, visoke stavbe v mestih 
> - "**delnoIzpostavljena**" - Stavbe na podeželju obdane z drevesi, stavbe obkrožene z drugimi stavbami, predmestja,
> - "**neizpostavljena**" - stavbe v mestih povprečne višine, stavbe v gozdovih

__`` zavetrovanost ``__
> Število izpostavljenih površin/fasad:  
> - "**enaFasada**" - Ena fasada izpostavljena vetru
> - "**vecFasad**" - Več fasad izpostavljenih vetru

## Notranji viri
Specifični sensibilni toplotni tok (TSG tabela 7.1.1). Določajo se za dve časovna bloka - v času ogrevanja (pozimi) in v času hlajenja stavbe. Notranja bremena v energetsko manj zahtevnih stavbah se opredelijo kot povprečne mesečne vrednosti vsote toplotnih tokov, ki jih oddajajo uporabniki, naprave in svetila.  
Če so notranja bremena toplotnih tokov v stavbi/coni manjša in snovnih tokov večja, kot navaja tabela 7.1.2, se upoštevajo dejanske vrednosti.
> 
> | Klasifikacija cone | Spec. senzibilni tok q<sub>s</sub> [W/m²] |
> |--------------------|------------------------------------------:| 
> | St-1               | 4,1                                       |
> | St-2               | 5,1                                       |
> | St-3               | 5,1                                       |
> | Go-1               | 22,4                                      |
> | Ho-1               | 6,0                                       |
> | Po-1               | 14,6                                      |
> | Tr-1               | 21,9                                      |
> | In-1               | po projektu                               |
> | Sd-1               | 8,8                                       |
> | Ra-1               | 17,6                                      |
> | Kn-1               | 17,6                                      |
> | Iz-1               | 19,5                                      |
> | Iz-2               | 19,5                                      |
> | Bo-1               | 13,2                                      |
> | Sp-1               | 13,3                                      |

__`` ogrevanje ``__
> Notranji viri v času ogrevanja cone v W/m²

__`` hlajenje ``__
> Notranji viri v času hlajenja cone v W/m²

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
| deltaPsi           |               |             | Dodatek [W/m2K] k U vrednosti konstrukcij v primeru, da niso specificirani toplotni mostovi |
|                    |               |             | |
| notranjaTOgrevanje |               |             | Notranja temperatura v času ogrevanja (TSG tabela 6.1.2)<br />stanovanjske stavbe 20°C, ostale 22°C |
| notranjaTHlajenje  |               |             | Notranja temperatura v času hlajenja (TSG tabela 6.1.2)<br />stanovanjske stavbe 26°C, ostale 25°C  |
|                    |               |             | |
| **infiltracija**   |               |             | Infiltracija zraka |
| &rarr;             | n50           |             | Stopnja tesnosti stavbe [h<sup>-1</sup>] |
| &rarr;             | lega          |             | Lega stavbe za izračun vpliva vetra:<br />-"**izpostavljena**" - Stavbe na odprtem podeželju, visoke stavbe v mestih <br />-"**delnoIzpostavljena** - Stavbe na podeželju obdane z drevesi, stavbe obkrožene z drugimi stavbami, predmestja", <br />-"**neizpostavljena** - stavbe v mestih povprečne višine, stavbe v gozdovih" |
| &rarr;             | zavetrovanost |             | Število izpostavljenih površin/fasad:<br />-"**enaFasada**" - Ena fasada izpostavljena vetru <br />-"**vecFasad**" - Več fasad izpostavljenih vetru |
|                    |               |             | |
| **notranjiViri**   |               |             | Specifični sensibilni toplotni tok (TSG tabela 7.1.1) |
| &rarr;             | ogrevanje     |             | V času ogrevanja stavbe (pozimi) |
| &rarr;             | hlajenje      |             | V času hlajenja stavbe (poleti) |
|                    |               |             | |
| toplotnaKapaciteta |               |             | Specifična toplotna kapaciteta [J/m2K] na m2 uporabne površine (TSG tabela 8.10.1)<br />- okna, vrata,... 0 J/m2K<br />- zelo lahke konstrukcije ... 80.000 J/m2K<br />- lahke konstrukcije ... 100.000 J/m2K<br />- srednje težke konstrukcije ... 165.000 J/m2K<br />- težke konstrukcije ... 260.000 J/m2K<br />- zelo težke konstrukcije ... 370.000 J/m2K |
|                    |               |             | |
| **TSV**            |               |             | Potrebe po topli sanitarni vodi |
| &rarr;             | steviloOseb   |             | Število oseb |
| &rarr;             | dnevnaKolicina|             | Dnevna količina tople vode po osebi |
|                    |               |             | |
| **prezracevanje**  |               |             | Podatki o prezračevanju cone za izračun ventilacijskih izgub |
| &rarr;             | vrsta         |             | Vrsta prezračevanja (**naravno**, **mehansko**, **rekuperacija**) |
| &rarr;             | **volumenDovedenegaZraka** |    | Volumni dovedenega zraka [m3/h]; namesto tega se lahko poda polje "izmenjava"   |
| &rarr;             | &rarr;        | ogrevanje   | Volumni dovedenega zraka v času ogrevanja (pozimi) |
| &rarr;             | &rarr;        | hlajenje    | Volumni dovedenega zraka v času hlajenja (poleti) |
| &rarr;             | **izmenjava** |             | Izmenjava dovedenega zraka [h<sup>-1</sup>]; lahko se poda namesto "volumenDovedenegaZraka"; v tem primeru se volumen izračuna kot `izmenjava * netoProstornina`  |
| &rarr;             | &rarr;        | ogrevanje   | Izmenjava dovedenega zraka v času ogrevanja (pozimi) |
| &rarr;             | &rarr;        | hlajenje    | Izmenjava dovedenega zraka v času hlajenja (poleti) |
| &rarr;             | izkoristek    |             | Izkoristek prezračevalnega sistema z rekuperacijo; samo pri `"prezracevanje.vrsta": "rekuperacija"`
|                    |               |             | |
| **ovoj**           |               |             | Podatki o ovoju cone - seznam transparentnih in netransparentnih konstrukcij, ki definirajo ovoj |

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