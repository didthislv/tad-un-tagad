# 🖼️ Galerija (portfolio) — `portfolio.html`

Lapa, kurā vienuviet redzami visi tavi saglabātie "Tad un Tagad" interaktīvie salīdzinājumi. Katrs ir kartīte ar savu slīdni, virsrakstu un datumiem. Faili var atrasties **mapē `galerija/` un jebkurā tās apakšmapē**, un galerija atrod tos visus.

## 1. Atvērt savā datorā vai telefonā (bez publicēšanas)

Ja `portfolio.html` atver ar dubultklikšķi (adrese sākas ar `file://`), pārlūks **neļauj lapai automātiski nolasīt mapi `galerija`**. Tā ir pārlūka drošības iespēja, kuru lapa nevar apiet. Tāpēc šajā režīmā lapa augšā parāda paziņojumu, un faili jāpievieno pašam:

- **Atvērt mapi:** nospied pogu un izvēlies mapi `galerija`. Visi `.html` faili tiek nolasīti, **arī no apakšmapēm**, un apakšmapju nosaukumi kļūst par kategorijām. Pēc jaunu failu ielikšanas mapē vienkārši nospied pogu vēlreiz: jau pievienotie netiks dublēti, pievienosies tikai jaunie. Darbojas Chrome, Edge, Firefox un Safari datorā.
- **Pievienot** vai **ievilkt** atsevišķus failus lapā.

Pievienotās kartītes **paliek pārlūkā** arī pēc lapas aizvēršanas, un tās ir atzīmētas ar zīmi **Lokāli**. Tās redzi tikai tu, tikai šajā pārlūkā. Noņemt var ar miskastes pogu, un pats fails netiek dzēsts. Faili ar identiskiem attēliem netiek pievienoti vairākas reizes.

**Ja gribi, lai mape tiktu nolasīta automātiski arī datorā**, palaid lapu no vietējā servera. Mapē ar `portfolio.html` atver komandrindu un palaid:

```
python -m http.server 8000
```

(Windows var rakstīt arī `py -m http.server 8000`.) Pēc tam pārlūkā atver `http://localhost:8000/portfolio.html`. Tad mape `galerija/` un visas tās apakšmapes tiek nolasītas pašas. Šim vajag instalētu Python.

## 2. Publiskā galerija (redz visi)

Lapu un failus ievieto tur, kur atrodas lietotne, piemēram, GitHub repozitorijā `tad-un-tagad`. Mapē `galerija/` vari veidot **cik vēlies apakšmapju**:

```
tad-un-tagad/
├── index.html              ← lietotne
├── portfolio.html          ← galerija
└── galerija/
    ├── tad-un-tagad-20261220-0900.html          ← bez mapes
    ├── riga/
    │   ├── tad-un-tagad-ratslaukums-riga-20261219-1628.html
    │   └── tad-un-tagad-brivibas-piemineklis-20261219-1630.html
    └── jelgava/
        └── vecpilseta/
            └── tad-un-tagad-vecrigas-iela-20261219-1628.html
```

**Apakšmapes kļūst par kategorijām.** Pirmās līmeņa mapes nosaukums (`riga`, `jelgava`) parādās kā filtra poga virs kartītēm ("Visi", "Riga", "Jelgava") un kā maza birka uz kartītes. Apakšmapes zem tām (`jelgava/vecpilseta`) tiek ieskaitītas augšējā kategorijā. Ja apakšmapju nav, filtra pogu nav.

**Kā galerija atrod failus** (tiek izmantots pirmais variants, kas dod rezultātu):

1. **`galerija/galerija.json`**, ja tāds ir. Tu pats nosaki, kas un kādā secībā tiek rādīts. Ceļi var būt arī ar apakšmapēm:
   ```json
   [
     "riga/tad-un-tagad-ratslaukums-riga-20261219-1628.html",
     {
       "file": "jelgava/vecpilseta/tad-un-tagad-vecrigas-iela-20261219-1628.html",
       "title": "Jelgavas vecpilsēta",
       "then": "1938",
       "now": "2026"
     }
   ]
   ```
   Ar objektu (`title`, `then`, `now`) vari pārrakstīt virsrakstu un datumus.
2. **GitHub** (automātiski, ja lapa atrodas uz `github.io`): lapa vienā pieprasījumā nolasa visu repozitorija failu koku un paņem visus `.html` failus no `galerija/` un tās apakšmapēm. Ja lapa atrodas uz tava paša domēna, bet faili ir GitHub repozitorijā, norādi to iestatījumos: `github:'didthislv/tad-un-tagad'`.
3. **Servera mapju saraksts** (parasti tas ir Apache/nginx `autoindex`). Galerija mēģina nolasīt mapju sarakstu līdz 4 līmeņiem dziļi. GitHub Pages mapju sarakstu nerāda, tāpēc tur tiek izmantots 1. vai 2. variants.

Faili `index.html` un `galerija.json` netiek rādīti kā kartītes.

> ⚠️ Galerija ielādē failus ar `fetch`, tāpēc automātiskā nolasīšana strādā tikai tad, kad lapa ir atvērta no `https://…` vai `http://localhost…` adreses. Ja `portfolio.html` atver kā failu datorā (`file://…`), izmanto pogu **Atvērt mapi** (skat. 1. punktu).
>
> ⚠️ GitHub koks atjaunojas uzreiz, bet GitHub Pages publicēšana aizņem 1–2 minūtes. Šajā laikā jaunais fails galerijā vēl nav pieejams un netiek rādīts. Pēc lapas atjaunošanas tas parādīsies.
>
> ⚠️ GitHub interfeiss bez pieslēgšanās atļauj ap 60 pieprasījumu stundā no vienas interneta adreses. Galerija izmanto vienu pieprasījumu uz lapas atvēršanu. Ja limits tiek pārsniegts, izmanto `galerija.json`.

## Kā ievietot jaunu salīdzinājumu

1. Lietotnē uzņem salīdzinājumu, izvēlies **Saglabāt → Interaktīvs (HTML)** un pēc vēlēšanās ieraksti virsrakstu un datumus.
2. Fails saglabājas ar unikālu nosaukumu: `tad-un-tagad-<virsraksts>-<datums>-<laiks>.html`.
3. Augšupielādē to GitHub repozitorija mapē `galerija/` vai kādā no tās apakšmapēm: GitHub lapā **Add file → Upload files**, kas der arī telefonā. Jaunu apakšmapi var izveidot, augšupielādes laukā norādot ceļu, piemēram, `galerija/riga/`.
4. Pēc 1–2 minūtēm tas parādās galerijā.

## Ko galerija protī

- Katrai kartītei savs slīdnis: velc ar pirkstu vai peli, vai izmanto slīdni zem attēla. Vertikālā ritināšana uz telefona netiek bloķēta.
- **Slīdņa pakustināšana** pēc noklusējuma notiek tikai **pirmajai kartītei sarakstā** un tikai vienu reizi, kad lapa atveras. Iestatījumā `nudge` vari izvēlēties: `'first'` (tikai pirmā), `'all'` (visas) vai `'none'` (nekur).
- **Izskats** ir tāds pats kā eksportētajiem HTML failiem: melns fons, plāns balts rāmis ap attēlu, virsraksts virs tā, datumi un balts slīdnis zem tā. Tēmu pārslēdzējs maina uz pretēju variantu (balts fons ar melnu rāmi). Lapa neizmanto ārējus fontus vai ikonu bibliotēkas, tāpēc tā ielādējas ātrāk un darbojas arī bez šiem resursiem.
- Poga ar paplašināšanas ikonu atver **lielu skatu** (aizver ar ✕, klikšķi ārpusē vai Esc).
- **Ielāde pēc vajadzības:** faili tiek ielādēti tikai tad, kad kartīte tuvojas ekrānam. Tāpēc galerija atveras ātri arī ar simtiem failu, un līdz tam kartītes vietā redzams pelēks laukums.
- Kartītē tiek rādīts virsraksts un datumi **Tad** un **Tagad**. Ja virsraksta nav, tiek rādīts datums no faila nosaukuma.
- Pārslēgi **LV / EN** un **tumšā / gaišā tēma** (izvēle tiek atcerēta).
- Ja fails nav lietotnes saglabāts interaktīvais HTML, galerija to nepievieno un parāda paziņojumu. Tas pats fails otrreiz netiek pievienots.
- Pievienojot failus, no tiem tiek nolasīti tikai abi attēli, virsraksts un datumi. Nekādi faila skripti netiek izpildīti.

## Ko mainīt pašam

Viss atrodas `portfolio.html` sākumā (meklē ar Ctrl+F):

| Meklē | Ko maina |
|---|---|
| `const CONFIG={` | **Mape** (`folder`), **saraksta fails** (`manifest`), GitHub nolasīšana (`githubAuto`, `github`), slīdņa pakustināšana (`nudge`: `'first'`, `'all'` vai `'none'`; `nudgeAmp`: kustības apjoms) |
| `[data-theme="dark"]` / `[data-theme="light"]` | Visas krāsas katrai tēmai: fons `--bg`, teksts `--fg`, rāmis `--frame`, slīdņa līnija `--track` un aizpildījums `--fill`, bumbulis `--thumb` |
| `:root{--maxw:1240px;--card-min:340px;--gap:24px}` | Lapas maksimālais platums, kartītes minimālais platums (mazāks = vairāk kolonnu) un atstarpe starp kartītēm |
| `.frame{padding:2px}` | **Rāmja biezums** ap attēlu (tāpat kā eksportētajos failos) |
| `.fchip{` | Kategoriju filtra pogu izskats |
| `.cap{` / `.dt{` | Virsraksta un datumu rindas teksta izmērs |
| `const I18N=` | Visi lapas teksti latviski un angliski |
| `<footer>` | Lapas kājene un saite uz didthis.lv |

## Kas vēl ir mainījies lietotnē

Interaktīvā HTML faila **nosaukums** vairs nav vienmēr `tad-un-tagad-interaktivs.html`, bet sastāv no virsraksta un laika zīmoga. Citas lietotnes funkcijas nav mainītas.
