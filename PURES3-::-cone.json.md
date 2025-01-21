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
> Prostornina, ki jo omejuje toplotni ovoj cone V<sub>e</sub> [m³]

__`` netoProstornina ``__
> Prostornina zraka v kondicionirani coni v V [m³]

__`` ogrevanaPovrsina ``__
> Kondicionirana površina cone A<sub>use</sub> [m²]

__`` dolzina``__
> Dolžina cone D [m]

__`` sirina ``__
> Širina cone Š [m]

__`` etaznaVisina ``__
> Etažna višina cone H [m]

__`` steviloEtaz ``__
> Število etaž v coni n [-]

__`` deltaPsi ``__
> Dodatek spec. koeficientu transmisijskih toplotnih izgub zaradi toplotnih mostov ΔΨ<sub>tb</sub> [W/(m²K)]
  TSG-004, 8.1.2, 3. odstavek:  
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
> Specifična toplotna kapaciteta na m2 uporabne površine C [J/m²K]  
> TSG tabela 8.10.1  
> | Konstrukcija               | Opis                                                                     | J/m²K     |
> |----------------------------|--------------------------------------------------------------------------|----------:| 
> | okna, vrata                |                                                                          | 0         |
> | zelo lahke konstrukcije    | Mavčne plošče, lesene obloge,...                                         | 80.000    |
> | lahke konstrukcije         | 5-10 cm votle opeke ali penjenega betona, masivne lesene konstrukcije,.. | 100.000   |
> | srednje težke konstrukcije | 10-20 cm votle opeke ali penjenega betona, vsaj 7cm masivne opeke,...    | 165.000   |
> | težke konstrukcije         | 7-12 cm masivne opeke ali betona,..                                      | 260.000   |
> | zelo težke konstrukcije    | >12 cm polne opeke ali betona,..                                         | 370.000   |

__`` notranjaTOgrevanje ``__
> Notranja operativna temperatura v času ogrevanja θ<sub>op</sub> [°C]  
  TSG tabela 6.1.2: Stanovanjske stavbe 20°C, ostale 22°C

__`` notranjaTHlajenje ``__
> Notranja operativna temperatura v času hlajenja θ<sub>op</sub> [°C]  
  TSG tabela 6.1.2: Stanovanjske stavbe 26°C, ostale 25°C

[__`` > infiltracija ``__](#infiltracija)
> Podobjekt za infiltracijo zraka v coni.

[__`` > notranjiViri ``__](#notranji-viri)
> Podobjekt za podatke o notranjih virih v coni.

[__`` > TSV ``__](#tsv)
> Podobjekt za podatke o topli sanitarni vodi v coni.

[__`` > razsvetljava ``__](#razsvetljava)
> Podobjekt za podatke o razsvetljavi v coni.

[__`` > prezracevanje ``__](#prezračevanje)
> Podobjekt za podatke o prezračevanju v coni.

[__`` > ovoj ``__](#ovoj)
[__`` > ovoj > netransparentneKonstrukcije ``__](#ovoj-netransparentnekonstrukcije)
[__`` > ovoj > transparentneKonstrukcije ``__](#ovoj-transparentnekonstrukcije)
> Podobjekt za podatke o ovoju cone.

## Infiltracija

__infiltracija > `` n50 ``__
> Stopnja tesnosti stavbe n<sub>50</sub> [h<sup>-1</sup>]  
  Število izmenjav zraka pri dogovorjeni (predpisani) razliki v zračnem tlaku v stavbi in v okolici,
  ki se ustvari z ventilatorjem v času preizkusa tesnosti, če ni navedeno drugače, pri 50 Pa

__infiltracija > `` lega ``__
> Lega stavbe za izračun vpliva vetra:
> - "**izpostavljena**" - Stavbe na odprtem podeželju, visoke stavbe v mestih 
> - "**delnoIzpostavljena**" - Stavbe na podeželju obdane z drevesi, stavbe obkrožene z drugimi stavbami, predmestja,
> - "**neizpostavljena**" - stavbe v mestih povprečne višine, stavbe v gozdovih

__infiltracija > `` zavetrovanost ``__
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

__notranjiViri > `` ogrevanje ``__
> Specifični senzibilni toplotni tok v času ogrevanja cone q<sub>s</sub> [W/m²]

__notranjiViri > `` hlajenje ``__
> Specifični senzibilni toplotni tok v času hlajenja cone q<sub>s</sub> [W/m²]

## TSV
Potrebe po topli sanitarni vodi. V primeru, da se v podobjektu TSV posameznih parametrov sanitarne vode ne podaja,
se avtomatsko upoštavajo parametri po TSG oz. po standardu. Če podobjekta "TSV" ni vključenega v coni, bo energija
za pripravo tople sanitarne vode znašala 0.

__TSV > `` steviloOseb ``__
> Število oseb/uporabnikov cone n<sub>os</sub> [-]

__TSV > `` dnevnaKolicina ``__
> Dnevna količina tople sanitarne vode po osebi V<sub>W,os,d</sub> [lit/d]

__TSV > `` toplaVodaT ``__
> Temperatura TSV na iztočnem mestu θ<sub>w,h</sub> °C.

__TSV > `` hladnaVodaT ``__
> Temperatura hladne vodovodne vode na vstopu v stavbo θ<sub>w,c</sub> °C.

## Prezračevanje
Določila glede prezračevanja cone, za izračun potrebo po prezračevanju. Posebno pozornost je potrebno nameniti podatkoma
"**izmenjava**" in "**volumenDovedenegaZraka**", ki sta med seboj povezana in se uporabi enega od njih (ne obeh).

__prezracevanje > `` vrsta ``__
> Vrsta prezračevanja cone. To polje določa tudi ostale parametre podobjekta "prezračevanje". Ena od vrednosti:
> - "**naravno**"
> - "**mehansko**"
> - "**rekuperacija**"

__prezracevanje > `` izmenjava ``__
> Število izmenjav zraka na uro glede na obdobje v letu (v času ogrevanja in v času hlajenja).  
> Izpolni se to polje ali polje "volumenDovedenegaZraka". Če je podano to polje, se volumen dovodenega zraka izračuna po formuli izmenjava * netoVolumen.  
>
> __`` prezracevanje > izmenjava > ogrevanje ``__  
> Število izmenjav zraka v času ogrevanja n [1/h]  
>
> __`` prezracevanje > izmenjava > hlajenje ``__  
> Število izmenjav zraka v času hlajenja n [1/h]


__prezracevanje > ``volumenDovedenegaZraka ``__
> Volumen dovedenega zraka zraka na uro. Izpolni se to polje ali polje "izmenjava"
> Če je podano to polje, se izmenjava izračuna po formuli volumenDovedenegaZraka / netoVolumen
>
> __prezracevanje > volumenDovedenegaZraka > ``ogrevanje ``__  
> Količina dovedenega zraka v času ogrevanja V [m³/h]  
>
> __prezracevanje > volumenDovedenegaZraka > ``hlajenje ``__  
> Količina dovedenega zraka v času hlajenja V [m³/h]

__prezracevanje > `` regulacija ``__
> Vrsta regulacije prezračevanja. Polje se uporabi samo pri vrstah "**mehansko**" in "**rekuperacija**".
> Ena od vrednosti:
> - "**brez**"
> - "**senzorPrisotnosti**"
> - "**senzorCO2**"
> - "**senzorStevilaLjudi**"

__prezracevanje > `` izkoristek ``__
> Referenčni izkoristek vračanja toplote prezračevalnega sistema z rekuperacijo η<sub>V</sub> [-]
  Številska vrednost od 0..1 (npr 0.9 za 90% izkoristek)

## Razsvetljava
Pri razsvetljavi sta bistvena podatka "**faktorDnevneSvetlobe**", ki je naveden v izkazu in
"**mocSvetilk**", ki določa potrebno energijo za razsvetljavo cone. Ostali podatki so namenjeni podrobnem
izračunu, kjer so podatki določeni po projektu.

__razsvetljava > `` faktorDnevneSvetlobe ``__
> Faktor dnevne svetlobe FDS<sub>T</sub> [-]  
  Številčni podatek med 0..1. Skladno s TSG 8.1.9  
  Raba energije za osvetlitev stavbe je odvisna tudi od naravne osvetlitve. Skladno s SIST EN 15193-1 se vpliv naravne
  osvetlitve na rabo energije TSS razsvetljave upošteva skladno s faktorjem dnevne svetlobe FDS, ki je skladno s standardom
  SIST EN 17037 določen za najbolj osvetljeno polovico energetske cone (FDS<sub>T</sub>), in povprečnim faktorjem dnevne
  svetlobe FDS<sub>TM</sub>, ki se določi za 95% površine cone zadrževanja v coni (prostoru).  
  Predpostavi se, da sta faktorja dnevne svetlobe določena pri načrtovanju stavbe in se v izkazu zgolj navedeta za vsako od energetskih con.
  Pri izračunu rabe električne energije za razsvetljavo se upoštava FDS<sub>T</sub>

__razsvetljava > `` mocSvetilk ``__
> Specifična električna moč svetil na enoto kondicionirane površine cone P'<sub>L,zn</sub> [W/m²]

__razsvetljava > `` faktorZmanjsanjaSvetlobnegaToka ``__
> Faktor zmanjšanja svetlobnega toka F<sub>C,zn</sub> [-]

__razsvetljava > `` faktorPrisotnosti ``__
> Faktor prisotnosti uporabnikov F<sub>O,zn</sub> [-]

__razsvetljava > `` ucinkovitostViraSvetlobe ``__
> Energijska učinkovitost vira svetlobe η<sub>L</sub> [lm/W]

__razsvetljava > `` osvetlitevDelovnePovrsine ``__
> Projektirana osvetlitev delovne površine E<sub>task</sub> [lx]

__razsvetljava > `` faktorZmanjsaneOsvetlitveDelovnePovrsine ``__
> Faktor zmanjšane osvetlitve delovne površine F<sub>CA</sub> [-]

__razsvetljava > `` faktorVzdrzevanja ``__
> Faktor vzdrževanja svetilk F<sub>MF</sub> [-]

__razsvetljava > `` faktorNaravneOsvetlitve ``__
> Faktor naravne osvetlitve cone F<sub>D,zn</sub> [-]

__razsvetljava > `` letnoUrPodnevi ``__
> Letno število ur delovanje električne razsvetljave v dnevnem času t<sub>D</sub> [-]

__razsvetljava > `` letnoUrPonoci ``__
> Letno število ur delovanje električne razsvetljave v nočnem času t<sub>N</sub> [-]

__razsvetljava > `` varnostna ``__
> Podatki o vgrajeni varnostni razsvetljavi
>
> __razsvetljava > `` > energijaZaPolnjenje ``__  
> Dovedena energija za polnjenje baterij varnostnih sijalk na m² uporabne površine W<sub>pe,zn,an</sub> [kWh/m²an]
>
> __razsvetljava > `` > energijaZaDelovanje ``__  
> Dovedena energija za regulacijo delovanja varnostnih sijalk na m² uporabne površine W<sub>pe,zn,an</sub> [kWh/m²an]


## Ovoj

### Netransparentne konstrukcije

Seznam netransparentnih konstrukcij (okna, vrata, garažna vrata, strešna okna,...) v predmetni coni.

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