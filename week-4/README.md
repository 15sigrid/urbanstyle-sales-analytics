# UrbanStyle – SQL agregatsioon (Nädal 4)

## 1. Projekti ülevaade
Kristi Tamm (CEO) vajab juhatuse koosolekuks koondnumbreid: keskmine tellimusväärtus, top kategooriad ja müügitrendid. Anna Mets (Marketing Lead) koordineerib tööd, nii et iga domeen (müük, kliendid, inventuur, turundus) annab oma koondandmed. Seekord ei piisa lihtsast SELECT-ist, vaja on GROUP BY, HAVING ja CTE-dega ehitatud ärianalüüse.

## 2. Grupi esitlus
Meeskonna koondraport: [link](https://docs.google.com/presentation/d/1YkMrbr_aHex9dxeDiMldX2Ad01wRYJSndMyFpmRTV18/edit?slide=id.p1#slide=id.p1)

## 3. Grupi liikmed ja tööjaotus

| Grupi liige | Roll | Analüüsi teema |
|-------------|------|----------------|
| Sigrid Nieländer | Roll A | Müügi koondandmed |
| Maarja Valmas | Roll B | Kliendigruppide analüüs |
| Marleen Aavere | Roll C | Inventuuristatistika |
| Marje Piirisild | Roll D | Turunduskampaaniate ROI |

Individuaalsed töökaustad 
- Sigrid Nieländer – [GitHubi link](https://github.com/15sigrid/data-analyst-portfolio/tree/main/week-4)
- Maarja Valmas – [GitHubi link](https://github.com/maarjavalmas/daca-portfoolio/tree/main)
- Marleen Aavere – [GitHubi link](https://github.com/marleen-aavere/daca-portfolio/blob/main/week-4/team_sales_analytics.md)
- Marje Piirisild – [GitHubi link](https://github.com/marjep1/daca-portfolio/tree/main/portfolio/week-4/Team)

## 4. Kasutatud andmetabelid
- `sales` – müügikirjed (Roll A, B, C, D)
- `products` – tooted (Roll A, C)
- `customers` – kliendid (Roll B, D)
- `web_logs` – veebilogi ja turunduskanalid (Roll D)

## 5. Kasutatud meetodid
Analüüsis kasutati SQL-päringuid ning järgmisi meetodeid:

- `GROUP BY` andmete rühmitamiseks.
- `HAVING` rühmitatud tulemuste filtreerimiseks.
- `COUNT`, `SUM`, `AVG`, `MIN`, `MAX` andmete loendamiseks ja koondamiseks.
- CTE (`WITH`) mitmeastmeliste päringute ehitamiseks.
- Window functions (`LAG`, `ROW_NUMBER`, `RANK`) järjestuse ja kuust-kuusse muutuse arvutamiseks.
- `CASE WHEN` klientide segmenteerimiseks ja kanalinimede puhastamiseks.
- `JOIN` ja `LEFT JOIN` tabelite ühendamiseks.
- `DATE_TRUNC` kuude kaupa rühmitamiseks.

## 6. Peamised tulemused

### Roll A – Müügi koondandmed
**Eesmärk:** Koostada Kristile müügistatistika raport: kuu- ja kategooriapõhised koondnumbrid ning kuised trendid.

**Analüüsi ülesanded:**
- Müük kuude kaupa: tellimuste arv, kogukäive ja keskmine tellimusväärtus (`DATE_TRUNC('month', sale_date)`).
- Müük kategooriate kaupa: `sales` ja `products` ühendamine, toodete arv, kogumüük, keskmine hind ja `HAVING` filter.
- Kuised trendid CTE-ga: kuust-kuusse muutus (`LAG`) ja kasvu protsent.

**Väljund:** 3 SQL päringut + kokkuvõtlik tabel (peamised leiud 3–5 lauses).

**Analüüsi tulemused:**
- Periood: 2024 (viimane täisaasta). Juhendi päring andis 21 kuud, kuna andmetes on 32 vigase tuleviku kuupäevaga müüki (2025-12…2026-06) – need jäid analüüsist välja.
- 2024 käive **1 470 358 €** · **5 137 tellimust** · keskmine tellimus **286,23 €**.
- Parim kuu **detsember** (170 623 €, +54,3% novembrist), halvim **jaanuar** (85 619 €, −33,7% detsembrist).
- Detsember 2024 vs detsember 2023: **+41 519 € (+32,2%)**.
- Suurimad langused: jaanuar −33,7%, september −24,6%, november −13,4%.
- TOP 3 kategooriat 2024: meeste riided 389 739 €, jalanõud 379 576 €, naiste riided 342 065 € – kokku ~76% käibest.

**Ärilised järeldused ja soovitused:**
- Müük on tugevalt hooajaline: tõus kevadel, stabiilne suvi, kõikuv sügis ja tipp detsembris. Jaanuari ja septembri langused on tõenäoliselt hooajalised, mitte probleemi märk.
- Novembri müük langes 13% vaatamata Black Fridayle – soovitus: uurida kampaaniate mõju (`promotions` tabel).
- Detsembri tipuks tasub varud ja töötajad varakult planeerida – detsembri käive kasvas aastaga 32%.
- Enne juhatuse raportit tuleb kuupäevavead parandada, muidu näitavad trendid vigaseid langusi.

### Roll B – Kliendigruppide analüüs

**Eesmärk:** Segmenteerida kliendid ostukäibe järgi (VIP / Regular / Uus), leida TOP kliendid ja koostada kliendiprofiili kokkuvõte Annale

**Analüüsi ülesanded:**
- Kliendigruppide analüüs CTE ja `CASE WHEN` abil (kliendi kogukulutus ja segment)
- TOP 10 klienti: `GROUP BY`, `SUM(total_price)`, `HAVING` vähemalt 2 tellimust
- Segmentide koondstatistika: klientide arv, keskmine käive ja VIP-klientide arv linnade kaupa
- Edasijõudnute tase: kliendi järjestamine linnas (`RANK() OVER (PARTITION BY city ...)`)

**Väljund:** 3 SQL-päringut + kokkuvõtlik tabel (segmentide jaotus + peamised leiud)

**Analüüsi tulemused:**

Analüüsisin 2551 ostnud klienti mis moodustas umbes 81% kõigist 3150 kliendist. Kliendid jagunesid kolme segmenti:

| Segment | Klientide arv | Osakaal | Keskmine kogukäive |
|---|---:|---:|---:|
| VIP | 93 | 3,6% | 6114,88 € |
| Regular | 1629 | 63,9% | 1129,68 € |
| Uus | 829 | 32,5% | 257,90 € |

TOP 10 suurima ostukäibega kliendi seast oli kõige suurema kogukäibega Tiina Pärn Tartust, kelle ostude summa oli 27 668,02 €. Ta oli teinud kokku 73 ostu.

VIP-kliente oli kõige rohkem Tallinnas (29), sellele järgnesid Tartu (21) ja Pärnu (17).

**Ärilised järeldused ja soovitused:**

Kuigi VIP-kliente oli ainult 3,6% ostnud klientidest, oli nende keskmine kogukäive teistest segmentidest palju suurem. See näitab, et VIP-kliendid on ettevõtte jaoks oluline kliendigrupp.

UrbanStyle võiks rohkem tähelepanu pöörata VIP-klientide hoidmisele, pakkudes neile näiteks personaalseid pakkumisi ja soodustusi. Samuti võiks proovida Regular-kliente rohkem ostma saada, et nad jõuaksid VIP-segmenti.

### Roll C – Inventuuristatistika
**Eesmärk:** Analüüsida tootekategooriaid, laoseisu ning müüdud vs laos suhteid, et leida probleemsed kategooriad.

**Analüüsi ülesanded:**
- Tootekategooriate koondandmed: toodete arv, keskmine, minimaalne ja maksimaalne hind.
- Müüdud vs laos: `products` ja `sales` ühendamine, `SUM(quantity)`, keskmine müüdud kogus toote kohta ja `HAVING` filter.
- Toodete järjestus kategooria sees: `ROW_NUMBER() OVER (PARTITION BY category ORDER BY retail_price DESC)`.
- Edasijõudnute tase: TOP 3 toodet igas kategoorias ja nende müügi jaotus.

**Väljund:** 3 SQL päringut + kokkuvõtlik tabel (kategooriate raport + soovitused).

**Analüüsi tulemused:**
- 12 toodet 362-st (3%) on duplikaadid (sama nimi ja hind, product_id 1351–1362). Unikaalseid tooteid on 350: meesteriided 81, jalanõud 71, lasteriided 68, naisteriided 68 ja aksessuaarid 62.
- Kõiki 350 unikaalset toodet on vähemalt kord müüdud. Esialgsed "müümata tooted" olid duplikaadid, mille müük oli 0.
- Müüdi kokku 18 379 ühikut. Enim müüsid meesteriided (4 121 ühikut) ja vähim aksessuaarid (3 231 ühikut).
- Käibe liider on jalanõud (774 034,75 €, 26,6%), millele järgnevad meesteriided (749 798,72 €) ja naisteriided (686 464,24 €). Lasteriided on käibes viimased (305 844,45 €, 10,5%). Jalanõud ületavad meesteriided käibes, kuigi müüdi vähem ühikuid, sest ühiku keskmine hind on kõrgem (207 € vs 182 €).
- Keskmine müük toote kohta on kõigil kategooriatel peaaegu sama (50,88–54,21 ühikut), seega kategooriate vahed tulevad peamiselt toodete arvust.
- Igas kategoorias moodustab TOP 3 toodet vaid 5–7% kategooria müügist ja TOP 1 ning TOP 3 vahe on 1–8 ühikut. Enimmüüdud toode on jalanõude "Moodne seemisnahkne oxfordid" (83 ühikut).

**Tulemused:**
Esialgne järeldus, et osa tooteid ei müü, oli eksitav ja tulenes andmekvaliteedi probleemist. Pärast duplikaatide välja filtreerimist on kategooriate müük ühtlane ja ükski kategooria ei jää toote kohta märgatavalt maha. Kolm suurimat kategooriat (jalanõud, meesteriided ja naisteriided) annavad kokku 76% käibest. Lasteriided on ühikutes kolmandad, aga käibes viimased madala keskmise hinna tõttu (83 € ühiku kohta).

**Soovitused:**
Eemaldada duplikaadid products tabelist või filtreerida need päringutes välja (product_id < 1351) ja lisada unikaalsuse kontroll. Prioritiseerida laoseisu ja turundust jalanõudele ja meesteriietele, sest need annavad üle poole käibest (52%). Kaaluda lasteriiete hinnapoliitikat (müügimaht korralik, käive väike). Kuna ükski toode ei domineeri, jälgida laoseisu kogu kategooria tasandil, mitte üksikute toodete põhjal.

### Roll D – Turunduskampaaniate ROI

Rolli D eesmärk oli analüüsida UrbanStyle'i müügitulemusi turunduskanalite lõikes ning hinnata, kuidas erinevad kanalid on seotud klientide ostukäitumise ja müügituluga.

Analüüsi käigus uuriti:
- milliste turunduskanalitega on seotud suurim müügitulu;
- kui palju kliente ja müügikirjeid on iga kanaliga seotud;
- milline on kanalite keskmine müügikirje väärtus;
- kuidas muutusid turunduskanalite müügitulemused 2023. ja 2024. aastal;
- kui suur osa müügitulust on seotud mitme turunduskanaliga või juhtudega, kus turunduskanalit ei olnud võimalik tuvastada.

#### 2. Andmed ja analüüsiperiood

Analüüsis kasutati järgmisi andmetabeleid:

- **sales** – müügiandmed, sealhulgas müügikuupäev, klient, müügisumma ja müügikanal;
- **customers** – klientide andmed;
- **web_logs** – klientide veebikäitumise ja liikluse allikate andmed.

Analüüsi periood oli **01.01.2023–31.12.2024**.

Müügiandmed ühendati klientide ja veebilogide infoga, et analüüsida klientide seost turunduskanalitega.

#### 3. Andmete töötlemine ja metoodika

Veebilogides esinesid turunduskanalite nimetused erineval kujul. Analüüsi võrreldavuse tagamiseks koondati samale kanalile viitavad nimetused ühtseks kategooriaks.

Kasutatud kanalite korrastamise reeglid:

| Algne väärtus | Ühtlustatud kanal |
|---|---|
| google, google_ads | google_ads |
| google organic, google_organic | google_organic |
| fb, facebook, facebook ads, facebook_ads, fb_ads | facebook |
| ig, instagram, instagram_ads, ig_ads | instagram |
| email_campaign | email |

Muud kanalite nimetused säilitati pärast tühikute eemaldamist ja väiketähtedeks muutmist.

Klientide liigitamisel kasutati järgmisi reegleid:
- **Üks kanal** – kliendi veebilogides esines üks tuvastatav turunduskanal.
- **Mitu kanalit** – kliendi veebilogides esines rohkem kui üks erinev turunduskanal.
- **Veebilogi puudub** – kliendile ei olnud võimalik veebilogide põhjal turunduskanalit tuvastada.

Müügiandmeid analüüsiti kliendi tasemel kanalite kategooriate alusel. Välditi müügiandmete otsest ühendamist mitme veebilogide reaga, sest see oleks võinud müügikirjeid dubleerida ja müügitulu valesti suurendada.

#### 4. Peamised analüüsitulemused

#### 4.1. Müügitulu kanalite lõikes

Kogu analüüsiperioodi müügitulu oli **2 700 116,92 eurot**.

Suurima müügituluga kategooria oli „Mitu kanalit”, mille müügitulu ulatus 2 022 777,45 euroni. See moodustas ligikaudu 74,9% kogu müügitulust.

„Veebilogi puudub” kategooria müügitulu oli 359 428,50 eurot ehk ligikaudu 13,3% kogu müügitulust.

See näitab, et suur osa müügitulust oli seotud klientidega, kelle ostuteekonnas esines mitu turunduskanalit, või klientidega, kelle puhul ei olnud võimalik kanalit tuvastada.

#### 4.2. Keskmine müügikirje väärtus

Kogu perioodi keskmised müügikirje väärtused kanalite lõikes:

| Turunduskanal | Keskmine müügikirje väärtus |
|---|---:|
| Email | 312,34 € |
| Google Ads | 306,39 € |
| Google Organic | 303,19 € |
| Instagram | 294,49 € |
| Direct | 289,45 € |
| Veebilogi puudub | 288,23 € |
| Mitu kanalit | 285,90 € |
| TikTok | 283,87 € |
| Facebook | 283,34 € |

Kõrgeim keskmine müügikirje väärtus oli Emaili kanalil, millele järgnesid Google Ads ja Google Organic.

Märkus: tegemist on keskmise müügikirje väärtusega (`AVG(total_price)`), mitte tingimata keskmise tellimuse väärtusega.

#### 4.3. Kanalite müügitulemuste muutus 2024. aastal

2024. aasta müügitulu võrreldes 2023. aastaga:

| Turunduskanal | Müügitulu muutus |
|---|---:|
| Google Ads | +150,4% |
| Instagram | +104,1% |
| Veebilogi puudub | +28,9% |
| Facebook | +27,0% |
| Mitu kanalit | +17,3% |
| Google Organic | +10,7% |
| Direct | +1,6% |
| TikTok | −10,1% |
| Email | −25,5% |

Kõige kiiremini kasvas Google Adsi ja Instagrami müügitulu. Samal ajal vähenes Emaili ja TikToki kanalitega seotud müügitulu.

#### 4.4. Ettevõtte müügitulu üldine muutus

| Näitaja | 2023 | 2024 |
|---|---:|---:|
| Müügitulu | 1 234 758,90 € | 1 470 358,02 € |
| Müügikirjete arv | 4 274 | 5 137 |

2024. aastal kasvas ettevõtte müügitulu võrreldes 2023. aastaga 235 599,12 euro võrra ehk 19,1%.

#### 5. Järeldused ja soovitused

Analüüsi põhjal saab teha järgmised järeldused ja ettepanekud:

1. **Google Ads ja Instagram:** nende kanalite müügitulu kasvas 2024. aastal kõige kiiremini. Soovitatav on analüüsida kasvu põhjuseid ja hinnata võimalusi edukate turundustegevuste laiendamiseks.

2. **Mitme kanali koosmõju:** ligikaudu 74,9% kogu müügitulust oli seotud klientidega, kelle veebilogides esines mitu kanalit. Soovitatav on uurida täpsemalt kanalite kombinatsioone ja klientide ostuteekonda.

3. **Emaili turundus:** Emaili kanaliga seotud müügitulu vähenes 2024. aastal 25,5%. Soovitatav on analüüsida languse põhjuseid ja hinnata e-posti kampaaniate tulemuslikkust.

4. **Turunduskanalite jälgitavus:** 13,3% kogu müügitulust oli seotud klientidega, kelle puhul ei olnud võimalik veebilogide põhjal turunduskanalit tuvastada. Soovitatav on parandada veebiliikluse ja turunduskanalite andmete kogumist.

5. **Turunduse tasuvuse hindamine:** tulevikus tuleks siduda turunduskampaaniate kulud müügitulemustega, et oleks võimalik arvutada kanalite tegelik tasuvus ja võrrelda turundusinvesteeringute efektiivsust.

#### 6. Analüüsi piirangud

Analüüsis kasutatud andmed ei võimaldanud otseselt siduda iga ostu konkreetse turunduskampaania või reklaamiga. Klientide liigitamine põhines nende veebilogides tuvastatud kanalitel.

Samuti puudusid analüüsis turundus- ja reklaamikulude andmed. Seetõttu ei olnud võimalik arvutada turunduskanalite ROI-d, ROAS-i ega kliendi hankimise kulu (CAC).

„Mitu kanalit” kategooria näitab, et kliendi veebilogides esines mitu erinevat kanalit, kuid ei võimalda kindlaks teha, milline kanal ostu otseselt mõjutas.

Seega kirjeldavad analüüsi tulemused turunduskanalitega seotud müügitulu ja klientide käitumist, mitte kanalite tegelikku kasumlikkust.


## 7. Ärilised soovitused
**Soovitus Annale (ja Kristile):** 
- Suurenda Google Adsi ja Instagrammi turunduse osakaalu
- Mõista paremini mitme turunduskanali koosmõju
- Paranda turunduskanalite tegeliku tasuvuse arvutamist

**Suurim üllatus:** 88,2% VIP klientidest (82 klienti 93-st) olid veebilogide põhjal kokku puutunud mitme turunduskanaliga

## 8. AI kasutamine
ChatGPT ja Claude abistas SQL-päringute koostamisel ja kontrollimisel, andmete analüüsimisel ning tulemuste tõlgendamisel, järelduste sõnastamisel ja turundussoovituste väljatöötamisel.
