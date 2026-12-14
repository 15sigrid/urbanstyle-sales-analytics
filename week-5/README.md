# Week 5 – Visualiseerimise disain

## Projekt

**UrbanStyle - müügi, turunduse ja operatsioonide ülevaade**

## Eesmärk

Analüüsida UrbanStyle'i müügi-, turundus- ja laoseisuandmeid ning esitada tulemused erinevatele ettevõtte juhtimisega seotud osapooltele sobivate diagrammide ja ülevaadetena. Iga meeskonnaliige keskendub oma valdkonnale ning töö lõpus koondame olulisemad tulemused ühiseks ülevaateks.

## Tulemused

Iga rolli tulemused esitatakse diagrammide ja lühikeste äritõlgendustena. Meeskonna ühises ülevaates tuuakse välja olulisemad leiud ning nende põhjal tehtavad ettepanekud.

### Roll A – CEO

![Roll_A](https://github.com/marjep1/daca-portfolio/blob/main/portfolio/week-5/dashboard.png)

KPI-d

- 2024 müügitulu: 1,5 mln € (+19% võrreldes 2023. aastaga)
- 2024 klientide arv: 2,9 tuhat (+26% võrreldes 2023. aastaga)
- Tehingute arv: 9,4 tuhat
- Keskmine tehinguväärtus: 287,4 €

Peamised järeldused

- Müügitulu kasv: 2024. aasta müügitulu oli ligikaudu 1,5 mln eurot, võrreldes 2023. aasta 1,2 mln euroga. Kasv oli ligikaudu 0,2 mln eurot ehk 19,1%.
- Detsembri müügiedu: Detsember on üks silmapaistvamaid kuid. See viitab tugevale hooajalisele nõudlusele aasta lõpus.
- Uute klientide arv: Uute klientide lisandumine on aastate lõikes olnud stabiilne.
- Kliendibaasi struktuur: 40% klientidest ei kuulu ühegi lojaalsustaseme alla

Soovitused

- Säilitada müügitulu kasv
- Kasutada detsembri müügipotentsiaali
- Suurendada uute klientide arvu ja hoida olemasolevaid
- Tugevdada kliendilojaalsust

### Roll B – Turundus
*Lisa siia diagrammide ekraanipildid ja peamised järeldused.*

### Roll C – Operatsioonid (Liis)

**Eesmärk:** Anda ülevaade müügitulust kaupluste lõikes, laoseisude jaotusest tootekategooriate järgi ning madala laoseisuga inventuurikirjetest.

**Dashboard:**

[Lisa siia enda Power BI dashboard'i ekraanipilt.]

**Analüüsitud näitajad ja diagrammid:**

1. **Müügitulu kaupluste lõikes** – võrdlesin Tallinna, Tartu, Pärnu ja Online-müügi tulusid.
2. **Laoseisude jaotus tootekategooriate järgi** – võrdlesin laos olevate ühikute koguseid erinevates tootekategooriates.
3. **Laoseisu olukord** – võrdlesin inventuurikirjete saadaolevat kogust tellimispunktiga, et tuvastada madala laoseisuga kirjed.

**Peamised tulemused ja järeldused:**

- **Müügitulu:** Tallinn moodustab ligikaudu 37,5% kogumüügist (1,09 mln €) ning Online-müük 34,8% (1,01 mln €). Need kaks müügikanalit annavad kokku 72,3% kogumüügist.
- **Laoseisude jaotus:** Suurim laokogus on meeste riiete kategoorias (101 277 ühikut) ning väikseim aksessuaaride kategoorias (50 125 ühikut).
- **Madal laoseis:** 216 inventuurikirjet on alla tellimispunkti, samal ajal kui 1174 kirjet on piisava laoseisuga. Madala laoseisuga kirjed vajavad täiendavat kontrolli.

**Äriline tõlgendus ja soovitused:**

- Jälgida Tallinna ja Online müügi varude vajadust, sest need moodustavad suure osa kogumüügist.
- Kontrollida madala laoseisuga inventuurikirjeid ning hinnata võimaliku juurdetellimise vajadust.
- Varude planeerimisel arvestada lisaks olemasolevale laokogusele ka toodete müügi ja nõudlusega.

**Kasutatud andmed ja töövahendid:**

- Andmetabelid: `sales`, `products`, `inventory`.
- Power BI Desktop – diagrammide ja dashboard'i koostamine.
- DAX – müügikoha kategoriseerimine ning laoseisu staatuse määramine.
- Supabase / PostgreSQL – andmete allikas.

### Roll D – Investor

![Investori koondvaade](https://github.com/marleen-aavere/daca-portfolio/blob/main/week-5/images/rollD_investori_koondvaade.png?raw=true)

**Koondvaade** võtab ühele ekraanile kokku UrbanStyle'i peamised näitajad ja kolme rolli (A, B, C) leiud.

**KPI-d:**
- Kogutulu: **2,91 M EUR**
- Aastane kasv 2024 vs 2023: **+19%**
- Aktiivsed kliendid: **2 551**
- Keskmine tellimus: **287,53 EUR**

**Diagrammid:** müügitulu kuude ja aastate lõikes (ainult täisaastad 2023 ja 2024), müügikanalite võrdlus (pood ja online) ning müük kaupluste lõikes.

**Kokkuvõte investorile:**
- UrbanStyle kasvas 2024. aastal 19% võrreldes 2023-ga, tugevaim kuu oli detsember (~170 000 EUR).
- Parim kanal on pood (65% müügist), kauplustest suurim on Tallinn (1,1 M EUR).

**Soovitus:** kasvatada online-müüki, mis on juba Tallinna poega peaaegu samal tasemel, ja toetada Tartu ning Pärnu kasvu.

**Githubi link:** [Marleeni README](https://github.com/marleen-aavere/daca-portfolio/tree/main/week-5)

## Meeskonna ühine kokkuvõte

**Peamine järeldus:**

UrbanStyle'i analüüs näitab, et ettevõtte müügitulu ja kliendibaas kasvasid 2024. aastal. Müügitulu suurenes võrreldes 2023. aastaga 19% ning klientide arv 26%. Müük on koondunud peamiselt füüsilistesse kauplustesse ja Online-kanalisse. Roll C analüüsi põhjal moodustavad Tallinn ja Online-müük kokku 72,3% kogumüügist.

**Soovitus ettevõttele:**

Jätkata müügi ja kliendibaasi kasvatamist, pöörata tähelepanu Online-müügi arendamisele ning jälgida laoseise, et olulistes müügikanalites ja tootekategooriates ei tekiks kaubapuudust. Samuti tuleks kontrollida madala laoseisuga inventuurikirjeid ja hinnata juurdetellimise vajadust.

**Suurim üllatus:**

Online-müügi osakaal on peaaegu sama suur kui Tallinna müügitulu osakaal. Tallinna ja Online-müügi peale kokku tuleb 72,3% kogumüügist. See näitab, kui oluline on ettevõtte jaoks nii suurima füüsilise kaupluse kui ka e-poe toimimine.

**Puuduvad andmed:**

Olemasolevate andmete põhjal ei saa täielikult hinnata, kas laovarud vastavad tulevasele nõudlusele. Selleks oleks vaja täpsemat infot toodete müügikiiruse, tarnijate tarneaegade ja tulevaste tellimuste kohta. Samuti vajab täiendavat kontrolli madala laoseisuga inventuurikirjete tegelik mõju müügile.

## Kasutatud tööriistad

- Power BI Desktop – andmete visualiseerimine ja dashboard'ide koostamine.
- Supabase / PostgreSQL – andmete salvestamine ja päringute tegemine.
- SQL – andmete pärimine ja analüüs.
- DAX – arvutatud veerud ja mõõdikud Power BI-s.
- GitHub – projekti dokumenteerimine ja tulemuste koondamine.

## AI kasutamine

AI-d kasutati õppetöö toetamiseks, sealhulgas SQL- ja DAX-lahenduste koostamise ning kontrollimise, Power BI visualiseeringute kujundamise ja analüüsitulemuste sõnastamise abistamiseks. Lõplikud andmed, diagrammid ja järeldused kontrolliti projekti käigus kasutatud andmete põhjal.
