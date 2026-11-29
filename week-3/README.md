# UrbanStyle – müügiandmete analüüs

## 1. Projekti ülevaade

Projekti eesmärk on analüüsida UrbanStyle'i müügi-, kliendi-, toote- ja turundusandmeid, kasutades SQL-päringuid ja andmebaasitabelite ühendamist. Analüüsi põhjal selgitame välja olulisemad müügitrendid, klientide ostukäitumise, toodete müügitulemused ning laoseisuga seotud probleemid.

## 2. Grupi esitlus

[UrbanStyle – grupi esitlus](https://docs.google.com/presentation/d/1V4vecJNvkw2XtjDkeAVUFLFo_mmHsj9XPD9e25hJWoQ/edit?slide=id.p1#slide=id.p1)

## 3. Grupi liikmed ja tööjaotus

| Grupi liige | Roll | Analüüsi teema |
|---|---|---|
| Maarja Valmas | Roll A | Müük ja kliendid |
| Marleen Aavere | Roll B | Kliendid ilma ostudeta |
| Marje Piirisild | Roll C | Tooted ja inventuur |
| Sigrid Nieländer | Roll D | Turunduskanalid ja müük |

### Individuaalsed töökaustad

- Maarja Valmas – [GitHubi link]
- Marleen Aavere – [GitHubi link](https://github.com/marleen-aavere/daca-portfolio/blob/main/week-3/team_sales_analytics.md)
- Marje Piirisild – [GitHubi link](https://github.com/marjep1/daca-portfolio/tree/main/portfolio/week-3/Team)
- Sigrid Nieländer – [GitHubi link](https://github.com/15sigrid/data-analyst-portfolio/tree/main/week-3)

## 4. Kasutatud andmetabelid

- `sales`
- `customers`
- `products`
- `inventory`

## 5. Kasutatud meetodid

Analüüsis kasutati SQL-päringuid ning järgmisi meetodeid:

- `INNER JOIN` ja `LEFT JOIN` tabelite ühendamiseks.
- `GROUP BY` andmete rühmitamiseks.
- `COUNT`, `SUM` ja `DISTINCT` andmete loendamiseks ja koondamiseks.
- `WHERE` tingimusi andmete filtreerimiseks.
- `ORDER BY` tulemuste järjestamiseks.

## 6. Peamised tulemused

### Roll A – Müükide ja klientide analüüs

**Eesmärk:** Ühendasin `sales`- ja `customers`-tabelid ning analüüsisin klientide ostusid, kogumüüki ja lojaalsustasemeid.

**Analüüsi tulemused:**

1. **TOP 10 klient:** suurima kogumüügiga klient oli Tiina Pärn (27 668,02 €).
2. **Enim oste linnade kaupa:** Tallinnas registreeriti 3601 ostu ning suurim kogumüük oli 1 006 252,88 €.
3. **Kogumüük lojaalsustaseme järgi:** kõige suurem kogumüük oli märkimata lojaalsustasemega klientidel (NULL) – 1 071 805,32 €.
4. **Teadaolevad lojaalsustasemed:** nende seas oli suurima kogumüügiga Silver-tase (593 470,07 €).
5. **Puuduv lojaalsustase:** 1260 kliendil ehk 40%-l kõigist 3150 kliendist puudus lojaalsustase.
6. **Üle keskmise kulutajad:** neid oli 763 ehk 29,90% ostnud klientidest (kokku 2552 ostnud klienti).

### Roll B – Kliendid ilma ostudeta

Analüüsisin klientide ja müügi tabeleid LEFT JOIN-iga, et tuvastada kliendid, kes on registreerunud, kuid pole kunagi ostnud.

Peamised leiud

  - 599 klienti 3150-st (19%) pole kunagi ostnud ehk iga viies klient.
  - 72% kadunud klientidest elab Tallinnas (231), Tartus (133) ja Pärnus (70).
  - Registreerimiskuu järgi vaadatuna kasvas ostudeta klientide arv 2024. aastal järsult: haripunkt oli detsembris 2024 ja jaanuaris 2025 (53 klienti kuus), kui 2023.       aasta kuukeskmine oli 7.
  - Kadunud klientidest 39% on ilma lojaalsustasemeta, 35% bronze-, 18% silver- ja 7% gold-tasemel. 44 gold-taseme klienti pole kordagi midagi ostnud.

Teostatud analüüs
  - Ühendasin tabelid customers LEFT JOIN sales ja filtreerisin WHERE sale_id IS NULL, et jääksid alles ainult ostudeta kliendid.
  - Võrdlesin kadunud ja aktiivseid kliente (599 vs 2551).
  - Jaotasin kadunud kliendid linnade, lojaalsustaseme ja registreerimiskuu järgi.

Tulemused
Ostudeta kliendid on koondunud suurimatesse linnadesse ja nende arv kasvas 2024. aasta lõpus järsult. Osa neist registreerus alles hiljuti ja nad võivad veel osta       (38% kadunutest registreerus viimase viie kuu jooksul), seega ei ole kõik 599 klienti kindlasti kaotatud. 

Soovitused
Kontrollida, kuidas lojaalsustasemeid antakse, sest gold-tase peaks tähendama aktiivset klienti. Selgitada välja, mis tõi 2024. aasta lõpus palju registreerujaid, kes pole siiani ostnud, ja miks nad ostuni ei jõudnud. Puhastada kliendiandmed (duplikaadid, tühikud ja tähesuurus nimedes), et andmed ei oleks moonutatud.

### Roll C – Toodete ja inventuuri analüüs

**Eesmärk:** Analüüsida toodete müügitulemusi ja laoseisu, tuvastada müümata tooted, selgitada välja edukaimad tooted ja tootekategooriad ning teha inventuuri täiendamise soovitusi.

**Analüüsi tulemused:**

1. **Müümata tooted:** LEFT JOIN-päringu abil tuvastasin 12 toodet, mille kohta müügikirjed puudusid. Kõige rohkem oli neid aksessuaaride kategoorias (5 toodet). Ülejäänud müümata tooted jagunesid naisterõivaste, lasterõivaste ja jalanõude kategooriate vahel (igaühes 2 toodet) ning meesterõivaste kategoorias (1 toode).

2. **TOP 10 suurima müügikäibega toodet:** suurima müügikäibega oli „Õhuline sünteetiline sporditossud“ (27 347,04 €, 35 müügikorda). Kõige rohkem müügikordi oli tootel „Õhuline linane jakk“ (41 müügikorda, 19 393,29 €). TOP 10 hulgas oli viis jalanõude, neli naisterõivaste ja üks meesterõivaste kategooria toodet.

3. **Müük kategooriate kaupa:** suurima kogumüügiga oli jalanõude kategooria (774 034,75 €), millele järgnesid meesterõivad (749 798,72 €) ja naisterõivad (686 464,24 €). Väikseima kogumüügiga oli lasterõivaste kategooria (305 844,45 €). Meesterõivaste kategoorias oli kõige rohkem tooteid (82) ja müügikirjeid (2266).

4. **Inventuuri analüüs:** ühendasin `products`- ja `inventory`-tabelid ning analüüsisin 1400 laoseisukirjet. Neist 1169 puhul oli laoseis piisav ja 231 puhul oli kogus võrdne tellimispunktiga või sellest väiksem. Negatiivse laoseisuga kirjeid oli 10. Kõikide toodete kohta oli inventuuris vähemalt üks vastav kirje.

**Ärilised järeldused ja soovitused:**

- Analüüsida 12 müümata toote müügipotentsiaali, hinda ja laoseisu ning kaaluda vajadusel allahindlust või sortimendist eemaldamist.
- Seada laoseisu täiendamisel prioriteediks suure müügikäibega tooted, eriti need, mille kogus on tellimispunktist väiksem.
- Pöörata erilist tähelepanu jalanõudele ja naisterõivastele, mis moodustasid suure osa TOP 10 toodetest.
- Kontrollida negatiivse laoseisuga kirjete õigsust ning jälgida varude olukorda regulaarselt eri asukohtades.

### Roll D – Turunduskanalid ja müük

**Eesmärk:** Ühendasin `sales`-, `customers`- ja `products`-tabelid ning analüüsisin, millised müügikanalid (pood ja online) toovad enim müüki, millised kliendid neid kasutavad ja kuidas kanalid erinevad linnade, tootekategooriate ja kaupluste lõikes.

**Analüüsi tulemused:**

1. **Kanalite võrdlus:** poekanal moodustab 65% kogumüügist (1 902 430 €, 6 656 ostu, 2 278 klienti); online 35% (1 006 748 €, 3 462 ostu, 1 706 klienti). Vähemalt 834 klienti ostab mõlemast kanalist.
2. **Müük per klient (ilma külalisostudeta):** poes 752 €, online'is 533 €.
3. **Ühe ostu keskmine summa:** kõigis kolmes kaupluses ja online-kanalis sarnane, ~273–291 €. Poes tehakse aga peaaegu kaks korda rohkem oste (6 656 vs 3 462) – poest ostetakse sagedamini.
4. **Linnad (kliendi elukoht):** kõigi 12 linna kliendid ostavad poest ~1,5–2× rohkem kui online'ist.
5. **Kategooriad:** kõige kallim keskmine ost on mõlemas kanalis jalanõudel (online 394 €, pood 372 €).
6. **Külalisostud:** 988 ostu (~10%) on tehtud ilma kliendikontota – need jäävad INNER JOIN-is välja ega ole turunduses sihitavad.
7. **Kauplused (edasijõudnute tase):** Tallinn 3 801, Tartu 1 797, Pärnu 1 058 ostu – Tallinnas 3,6× rohkem kui Pärnus. Online-ostud ei ole kauplustega seotud (`store_location` = NULL).

**Ärilised järeldused ja soovitused:**

- Müügi kasv tuleb ostude arvust, mitte ostu suurusest – turunduse eesmärk on suurendada ostusagedust ja ostjate arvu.
- Suunata turundus klientide tagasivõitmisele ja online-kanali osakaalu suurendamisele (online-müük on poemüügist peaaegu poole väiksem: 1,01 vs 1,90 milj €).
- Pärnu klientidele võiks testida online-kampaaniat, et näha, kas nende ostude arv kasvab.

**Lisaleid:** Kontrollisin päringutega, et 12 müümata toodet on Nädal 2 duplikaattooted (ID 1351–1362) ja 599 kadunud kliendist vähemalt 146 on topeltprofiilid (sama e-post teise kliendi-ID all).

## 7. Ärilised soovitused

Suunata kampaania 453 eeldatavale ostuta kliendile ja tuua lojaalsusprogrammi 40% suurima müügiga kliente, kes on sellest hetkel väljas. 

